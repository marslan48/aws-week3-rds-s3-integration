# Step-by-Step Deployment Guide (Tasks 1–10)

Replace placeholders: `REGION` (use the same Region as Week 1/2, e.g. `ap-south-1`), `YOUR_BUCKET_NAME`
(globally unique, e.g. `arslan-week3-<random 6 digits>`), `ENDPOINT` (RDS endpoint).
Take screenshots at every **📸 SS-xx** marker (see `SCREENSHOTS.md`). Hide account ID, passwords, keys.

---
## Phase 0 – Prerequisites
- Week 2 EC2 instance running in a public subnet, with security group `app-sg` (call yours whatever it is).
- In `app-sg` allow inbound **TCP 8000 from My IP only** (SSH 22 from My IP only).
- VPC must have **two private subnets in two different AZs** (e.g. `10.0.11.0/24` in AZ-a, `10.0.12.0/24` in AZ-b)
  whose route table has **no route to the Internet Gateway**. Create them in VPC → Subnets if missing. 📸 SS-01

## Phase 1 – Task 1: DB subnet group
Console → RDS → **Subnet groups → Create DB subnet group**
- Name `week3-db-subnet-group`, VPC = your VPC, AZs = two AZs, Subnets = the two **private** subnets. 📸 SS-02

## Phase 2 – Task 2: Private database + security group
1. EC2 → Security Groups → **Create** `rds-sg` (same VPC). Inbound: **MySQL/Aurora (3306), Source = `app-sg` (select the SG, not an IP/CIDR)**. 📸 SS-03
2. RDS → **Create database** → Standard create:
   - Engine **MySQL 8.0**; Template **Free tier** or **Dev/Test** (use what the instructor approved)
   - DB identifier `week3-db`; master user `admin`; self-managed password (long, random; store in your password manager)
   - Instance **db.t3.micro** (or db.t4g.micro), **Single-AZ**, storage **gp3 20 GiB**, **disable** storage autoscaling
   - Connectivity: your VPC, subnet group `week3-db-subnet-group`, **Public access = No**, VPC SG = `rds-sg` only
   - Additional configuration: **Initial database name = `week3db`**, backup retention **1 day** (see Task 10), encryption ON (default),
     Performance Insights OFF, Enhanced monitoring OFF, Deletion protection OFF (so you can clean up)
3. After status = *Available*: 📸 SS-04 (Connectivity & security tab: Publicly accessible **No**, endpoint, subnet group, SG), 📸 SS-05 (Configuration tab)

## Phase 3 – Task 3: Create table + secure config
SSH to EC2, then:
```bash
sudo dnf install -y git python3-pip mariadb105
sudo mkdir -p /opt/week3 && sudo chown ec2-user /opt/week3
git clone https://github.com/<you>/aws-week3-rds-s3-integration.git /opt/week3
cd /opt/week3
mysql -h ENDPOINT -u admin -p week3db < schema/schema.sql      # password prompt – never put it on the command line
mysql -h ENDPOINT -u admin -p week3db -e "SHOW TABLES; SELECT * FROM records;"   # 📸 SS-06
```
Create the config **on the server only** (not in git):
```bash
sudo cp .env.example /etc/week3-app.env
sudo nano /etc/week3-app.env          # fill DB_HOST, DB_PASSWORD, S3_BUCKET ...
sudo chown root:ec2-user /etc/week3-app.env && sudo chmod 640 /etc/week3-app.env
```
**Optional challenge (Parameter Store):** Systems Manager → Parameter Store → Create `/week3/db/password` as **SecureString**
(Standard tier = free; default AWS-managed key = free). Remove `DB_PASSWORD` from the env file and set
`DB_PASSWORD_SSM_PARAM=/week3/db/password`. Add `iam/ssm-optional-policy.json` (edit ARNs) to the role. 📸 SS-07 (hide value)

## Phase 4 – Task 5: S3 bucket
S3 → **Create bucket**: name `YOUR_BUCKET_NAME`, Region = same Region, ACLs disabled,
**Block all public access = ON (all 4 boxes)**, **Bucket Versioning = Enable**, Default encryption **SSE-S3**. 📸 SS-08 (Permissions: Block public access)
- Permissions → Bucket policy → paste `s3/bucket-policy.json` (replace bucket name) – denies non-TLS access.
- Management → Lifecycle rule → create rule from `s3/lifecycle.json` (expire non-current versions after 7 days → controls versioning cost). 📸 SS-09
- Create folder/prefix `uploads/`.

## Phase 5 – Tasks 6 & 7: IAM role + instance profile
1. IAM → Policies → Create policy → JSON → paste `iam/s3-app-policy.json` (replace bucket name) → name `week3-s3-uploads-policy`. 📸 SS-10
2. IAM → Roles → Create role → Trusted entity **AWS service → EC2** → attach `week3-s3-uploads-policy` → name `week3-ec2-app-role`. 📸 SS-11 (Permissions + Trust relationships)
   (Console creates the instance profile of the same name automatically.)
3. EC2 → Instance → **Actions → Security → Modify IAM role** → select `week3-ec2-app-role` → Update. 📸 SS-12
4. Instance → Actions → Instance settings → **Modify instance metadata options** → IMDSv2 = **Required** (good practice).
5. Verify (no keys configured anywhere): `aws sts get-caller-identity` → ARN must contain `assumed-role/week3-ec2-app-role`. 📸 SS-13
   Also run `ls ~/.aws` → "No such file" (proves no stored keys).

## Phase 6 – Tasks 4 & 8: Run the app
```bash
cd /opt/week3
python3 -m venv venv && source venv/bin/activate
pip install -r app/requirements.txt
sudo cp deploy/week3-app.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now week3-app
sudo systemctl status week3-app            # 📸 SS-14
curl -s localhost:8000/health              # {"db":"ok","s3":"ok"}
```
Browse `http://<EC2-public-IP>:8000/` → add / edit / delete records, upload / list / download files. 📸 SS-15, SS-16, SS-17
Run `BASE=http://localhost:8000 ./scripts/test_crud.sh` 📸 SS-18 and `./scripts/test_s3.sh` 📸 SS-19.
S3 console → bucket → `uploads/` shows the file; open its **Object URL** in a browser → **AccessDenied** 📸 SS-20.

## Phase 7 – Task 9: Allowed vs denied tests
```bash
BUCKET=YOUR_BUCKET_NAME REGION=REGION RDS_HOST=ENDPOINT ./scripts/test_denied.sh | tee docs/test_denied_output.txt   # 📸 SS-21
```
Also from **your laptop** (outside the VPC): `nc -vz -w 5 ENDPOINT 3306` (or `Test-NetConnection ENDPOINT -Port 3306`) → **times out** 📸 SS-22.
Optional proof the SG rule matters: temporarily remove the `app-sg` source from `rds-sg`, show `/health` → db error, restore it
(this is also a great **troubleshooting scenario** for the demo). 📸 SS-23

| # | Test | Expected | Why |
|---|------|----------|-----|
| 1 | List `uploads/` as role | Allowed | `s3:ListBucket` w/ prefix condition |
| 2 | Put/Get `uploads/x` as role | Allowed | `s3:PutObject/GetObject` on `uploads/*` |
| 3 | Delete object as role | **AccessDenied** | `s3:DeleteObject` not granted (implicit deny) |
| 4 | Write `other/x` | **AccessDenied** | resource outside `uploads/*` |
| 5 | List bucket root | **AccessDenied** | prefix condition not satisfied |
| 6 | Change Block Public Access | **AccessDenied** | action not in policy |
| 7 | Anonymous GET object URL | **403** | Block Public Access + no public grant |
| 8 | Laptop → RDS:3306 | **Timeout** | no public IP; SG only trusts `app-sg` |
| 9 | EC2 → RDS:3306 | Open | `rds-sg` allows source `app-sg` |

## Phase 8 – Task 10: Backup, versioning, retention (write in report)
- RDS automated backups: retention 1 day (min useful), PITR; RPO ≈ 5 min (transaction logs are shipped every ~5 minutes); RTO = restore time of a new instance (minutes–tens of minutes).
  Backup storage up to the size of provisioned storage is free; delete automated backups with the instance at cleanup.
- S3 versioning ON: protects against overwrite/accidental delete; cost = every version is billed → lifecycle expires non-current versions after 7 days.
- Retention: synthetic data only, delete everything after instructor verification (unless retention approved).
📸 SS-24 (RDS Maintenance & backups tab), SS-25 (S3 versioning enabled)

## Phase 9 – Cleanup (after instructor verification)
Export all screenshots first. Then run `scripts/cleanup.sh` (admin credentials, e.g. CloudShell) and finish manually:
delete `rds-sg`, detach role from EC2, delete IAM role + policy, delete SSM parameter, stop EC2 (or terminate if Week 2 no longer needed).
Verify in Billing → Bills/Cost Explorer next day. 📸 SS-26 (RDS list empty, bucket gone)

## Phase 10 – GitHub
```bash
git init && git add . && git status                 # confirm no .env / secrets listed
git grep -nEi "AKIA|aws_secret|password *= *[^<]" || echo "clean"   # 📸 SS-27
git commit -m "Week 3: RDS + S3 + IAM role integration" && git branch -M main
git remote add origin https://github.com/<you>/aws-week3-rds-s3-integration.git && git push -u origin main
```
