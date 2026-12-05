# Technical Report – Week 3: Integrate a Database and Cloud Storage

**Program:** IT-Simplera Solutions – Cloud Computing AWS  
**Student:** Arslan Mustafa Khan  **Submission date:** [FILL]  
**GitHub repository:** [FILL URL]  **AWS Region:** [FILL e.g. ap-south-1]

> Items marked **[FILL]** must be replaced with your real values/observations after you run the deployment. Do not submit invented results.

## 1. Objective
Extend the Week 2 EC2-hosted application with Amazon RDS (structured data) and Amazon S3 (file storage) while enforcing private networking and role-based AWS access without hard-coded credentials.

## 2. Architecture
![Architecture](docs/architecture.png)

- **Compute:** EC2 (public subnet) runs Flask/gunicorn on port 8000; SG `app-sg` allows my IP only.
- **Database:** RDS MySQL 8.0, db.t3.micro, 20 GiB gp3, Single-AZ, in a DB subnet group spanning two private subnets (two AZs). Public access disabled.
- **Network control:** `rds-sg` allows TCP 3306 only from the *security group* `app-sg` (reference by SG, so it survives IP changes).
- **Storage:** private S3 bucket `[FILL]`, Block Public Access on, versioning on, SSE-S3, TLS-only bucket policy.
- **Identity:** EC2 instance profile → role `week3-ec2-app-role` with a least-privilege policy. The SDK default credential chain obtains temporary credentials from instance metadata (IMDSv2).

## 3. Implementation by task
| Task | What was done | Evidence |
|------|---------------|----------|
| 1 | DB subnet group `week3-db-subnet-group` using two private subnets in two AZs; low-cost engine/instance as approved | SS-01, SS-02 |
| 2 | RDS deployed with Public access = No; `rds-sg` inbound 3306 from `app-sg` only | SS-03, SS-04, SS-05 |
| 3 | Database `week3db`, table `records` (`schema/schema.sql`); configuration via environment file / SSM, never committed | SS-06, SS-07 |
| 4 | Flask app CRUD against RDS (parameterised queries, input validation) | SS-15, SS-16, SS-18 |
| 5 | S3 bucket with Block Public Access (all 4 settings), unique name, same Region | SS-08 |
| 6 | IAM role + policy limited to `ListBucket` (prefix `uploads/`) and `Get/PutObject` on `uploads/*` | SS-10, SS-11 |
| 7 | Role attached through instance profile; app uses boto3 default chain; no access keys exist (`~/.aws` absent) | SS-12, SS-13 |
| 8 | Upload / list / download via `/api/files`; objects private; SSE-S3; file-type and size limits | SS-17, SS-19, SS-20 |
| 9 | Allowed and denied tests (Section 5) | SS-21, SS-22, SS-23 |
| 10 | Backup, versioning and retention documented (Section 7) | SS-24, SS-25 |

### Least-privilege policy (`iam/s3-app-policy.json`)
```json
{ "Statement": [
  { "Sid":"ListOnlyUploadsPrefix","Effect":"Allow","Action":"s3:ListBucket",
    "Resource":"arn:aws:s3:::BUCKET","Condition":{"StringLike":{"s3:prefix":["uploads/","uploads/*"]}} },
  { "Sid":"ReadWriteUploadsObjectsOnly","Effect":"Allow","Action":["s3:PutObject","s3:GetObject"],
    "Resource":"arn:aws:s3:::BUCKET/uploads/*" } ] }
```
Design choice: no `s3:DeleteObject`, no wildcard actions/resources. The application needs only upload, list and download.

## 4. Security design
| Risk | Control |
|------|---------|
| Database exposed to Internet | Private subnets, no public IP, SG chained to app-sg |
| Leaked credentials in Git | Env file outside repo, `.gitignore`, optional SSM SecureString, secret scan (SS-27) |
| Long-lived access keys | None; role provides temporary credentials via IMDSv2 |
| Public bucket / object | Block Public Access, no ACLs, private objects, TLS-only policy |
| Over-broad permissions | Action + resource + prefix scoping; no delete |
| SQL injection | Parameterised queries (PyMySQL placeholders) |
| Malicious upload | `secure_filename`, extension allow-list, 5 MB limit, SSE-S3 |

## 5. Test results
Fill **Actual** from your terminal output (SS-18, SS-19, SS-21, SS-22).

| ID | Test | Expected | Actual |
|----|------|----------|--------|
| T1 | CRUD via `test_crud.sh` | All PASS | [FILL] |
| T2 | S3 upload/list/download | Identical file, `.exe` rejected | [FILL] |
| T3a | Role lists `uploads/` | Allowed | [FILL] |
| T3b | Role put/get `uploads/x` | Allowed | [FILL] |
| T3c | Role deletes object | AccessDenied (no `s3:DeleteObject`) | [FILL] |
| T3d | Role writes `other/x` | AccessDenied (outside `uploads/*`) | [FILL] |
| T3e | Role lists bucket root | AccessDenied (prefix condition) | [FILL] |
| T3f | Anonymous GET of object URL | 403 (Block Public Access) | [FILL] |
| T4 | Laptop → RDS:3306 | Timeout | [FILL] |
| T5 | EC2 → RDS:3306 | Open | [FILL] |

**Denied-access explanation (for the demo):** IAM is deny-by-default. The role policy contains no `s3:DeleteObject` allow, so a delete request has no matching Allow and returns *AccessDenied* (implicit deny). Anonymous requests are blocked by Block Public Access and by the absence of any public grant, returning 403. The laptop cannot reach RDS because the instance has no public address and the SG only trusts `app-sg`, so packets are dropped (connection timeout, not a refusal).

## 6. Troubleshooting scenario
Replace with the one you actually performed. Suggested demo (SS-23):
1. **Symptom:** `/health` returns `{"db":"error: OperationalError","s3":"ok"}` after removing the `app-sg` source from `rds-sg`.
2. **Diagnosis:** `/dev/tcp/ENDPOINT/3306` times out from EC2 → network layer, not credentials (an auth error would return "Access denied", not a timeout); S3 still ok → role unaffected.
3. **Fix:** re-add inbound 3306 with source `app-sg`; `/health` returns ok.
4. **Lesson:** timeout ⇒ SG/route problem; "Access denied for user" ⇒ DB credentials/grants.
Other issues commonly hit: DB subnet group needs two AZs; role attached but app started before attachment (restart service); wrong Region in `AWS_REGION`; bucket name not globally unique.

## 7. Backup, versioning and data retention
- **RDS automated backups:** retention 1 day (short approved test window), point-in-time restore enabled. **RPO ≈ 5 minutes** (transaction logs uploaded about every 5 minutes); **RTO** = time to restore into a new instance and repoint the app (typically minutes to tens of minutes). Automated backups are deleted with the instance at cleanup.
- **S3 versioning:** enabled to recover from overwrites/accidental deletes. Cost implication: every version is billed as stored data, so a lifecycle rule expires non-current versions after 7 days and aborts incomplete multipart uploads.
- **Retention:** synthetic data only; all DB data and bucket contents (including versions) are deleted after instructor verification unless retention is approved.

## 8. Cost control
Smallest approved instance (db.t3.micro), 20 GiB gp3, Single-AZ, no Performance Insights/Enhanced Monitoring, no NAT gateway, 1-day backups, lifecycle expiry, cleanup right after verification. Check Billing/Cost Explorer the next day. [FILL: confirm]

## 9. Cleanup performed
RDS deleted (no final snapshot, automated backups removed), subnet group deleted, bucket emptied (all versions) and deleted, IAM role/policy deleted, `rds-sg` deleted, EC2 stopped/terminated, SSM parameter deleted. Evidence: SS-26. [FILL date]

## 10. Conclusion
The application now persists records in a private RDS database and files in a private S3 bucket. Access relies on security-group chaining and an instance role with least-privilege permissions; no credentials are stored in code or GitHub. Denied-access tests confirm the controls work as designed.

## Appendix A – Screenshot index
See `docs/SCREENSHOTS.md` (SS-01 … SS-27) and insert images in `docs/screenshots/`.

## Appendix B – Viva / demo questions
1. *Why a DB subnet group with two AZs if Single-AZ?* RDS requires subnets in ≥2 AZs so Multi-AZ/failover is possible later.
2. *Why reference a security group instead of a CIDR?* It follows instances automatically and states intent (only the app tier).
3. *How does the app get S3 credentials?* boto3 default chain → instance metadata → temporary role credentials, auto-rotated.
4. *Why does list need a Condition but get/put don't?* `ListBucket` applies to the bucket ARN; the prefix condition limits which keys can be listed.
5. *Difference between Block Public Access and the IAM policy?* BPA stops public ACL/policy exposure account-/bucket-wide; IAM controls *who* (the role) may do *what*.
6. *What does versioning cost?* Each non-current version is billed; lifecycle rule limits it.
