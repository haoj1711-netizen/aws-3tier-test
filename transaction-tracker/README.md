# AWS three-tier web architecture | Transaction tracker

**Domain** `sleepingpolarbear.space` · **Region** Asia Pacific (Malaysia) · **Stack** React, Nginx, Node.js, Express, PM2 and MySQL

I deployed a transaction tracker on AWS and separated the public entry point, web servers, API and database. I used two Auto Scaling groups so the web and API tiers could scale independently. I also configured a custom domain, HTTPS, WAF and separate caching rules for static files and API calls.

> **Project status** — I removed the RDS database and three NAT gateways after testing to reduce costs. This guide documents the original deployment and provides settings for rebuilding it.

## Architecture

[![AWS architecture for sleepingpolarbear.space with CloudFront, two load balancers, private EC2 tiers and RDS MySQL](architecture/aws-three-tier.png)](architecture/AWS-Architecture.pdf)

[Open the full-size PDF](architecture/AWS-Architecture.pdf) · [View the diagram](architecture/aws-three-tier.png)

| Component | Configuration |
|---|---|
| Networking | 1 VPC · 3 Availability Zones · 12 subnets · 10 route tables · 1 internet gateway · 3 zonal NAT gateways |
| Access | 6 security groups · 2 temporary EC2 builders used as jump hosts · 2 IAM instance profiles |
| Compute | 2 custom AMIs · 2 launch templates · 2 Auto Scaling groups (ASGs) |
| Load balancing | 1 internet-facing and 1 internal Application Load Balancer (ALB) · 2 target groups |
| Data and deployment | Private RDS MySQL · Secrets Manager · private S3 release bucket |
| Monitoring and audit | CloudWatch alarms · 3 SNS topics · CloudTrail · VPC Flow Logs to S3 |
| DNS and delivery | Hostinger registration · Route 53 · ACM certificate · CloudFront · AWS WAF |

**Follow one request.** A browser opens `https://sleepingpolarbear.space/api/transaction`. Route 53 resolves the domain to CloudFront. CloudFront forwards the API request to the public ALB. Nginx removes `/api/` and sends `/transaction` to the internal ALB on port 80. That ALB connects to Express on port 4000. Express queries MySQL on port 3306.

## What I tested

Repeated JavaScript and CSS requests initially missed the cache. Nginx supplied no freshness headers, so I added a dedicated `/static/*` cache behavior. I repeated the requests at CloudFront’s Kuala Lumpur edge, `KUL51-P2`.

| Request | First response | Repeat response | HTTP |
|---|---|---|---|
| JavaScript bundle | Miss | **Hit** | 200 |
| CSS stylesheet | Miss | **Hit** | 200 |
| Homepage | Miss | Miss | 200 |
| `HEAD /api/transaction` | Miss | Miss | 200 |

The API check verified reachability. Step 12 includes a separate test for database writes.

## Rebuild the project

[Network](#1-create-the-vpc-and-subnets) · [Security](#3-create-the-security-groups) · [Database](#6-create-rds-mysql-and-the-secret) · [Compute](#8-create-target-groups-and-load-balancers) · [Domain](#11-connect-the-domain-and-cloudfront) · [Tests](#12-verify-the-deployment)

I adapted the application from [Harish N Shetty’s workshop](https://github.com/harishnshetty/3-tier-aws-15-services) · [Video walkthrough](https://youtu.be/wPrktKBkBQk) · [Author’s projects](https://harishnshetty.github.io/projects.html).

The following tables use the original subnet and routing plan. Names and sizing are examples where the deployed settings were not recorded.

Use AWS CLI v2 with a deployment identity, Bash, a domain you control and a budget alert. Replace the example names, bucket placeholders and DNS values with your own. Use synthetic data in this lab. The demo API has no user authentication.

### 1. Create the VPC and subnets

In **VPC → Your VPCs → Create VPC**, choose **VPC only**. Create `3-tier-vpc` with `10.75.0.0/16` in `ap-southeast-5`. Enable DNS resolution and DNS hostnames. Disable automatic public IPv4 assignment for private subnets.

The resource names below follow the workshop. The suffix `1a` is a name tag. Select the actual Malaysia zone `ap-southeast-5a` in the console.

| Subnet name | AZ | IPv4 CIDR | Route table association | Default target |
|---|---|---|---|---|
| `Public-Subnet-1a` | 5a | `10.75.1.0/24` | `3-tier-Public-rt` | IGW |
| `Public-Subnet-1b` | 5b | `10.75.2.0/24` | `3-tier-Public-rt` | IGW |
| `Public-Subnet-1c` | 5c | `10.75.3.0/24` | `3-tier-Public-rt` | IGW |
| `Web-Private-Subnet-1a` | 5a | `10.75.4.0/24` | `3-tier-web-Private-rt-1a` | NAT A |
| `Web-Private-Subnet-1b` | 5b | `10.75.5.0/24` | `3-tier-web-Private-rt-1b` | NAT B |
| `Web-Private-Subnet-1c` | 5c | `10.75.6.0/24` | `3-tier-web-Private-rt-1c` | NAT C |
| `App-Private-Subnet-1a` | 5a | `10.75.7.0/24` | `3-tier-app-Private-rt-1a` | NAT A |
| `App-Private-Subnet-1b` | 5b | `10.75.8.0/24` | `3-tier-app-Private-rt-1b` | NAT B |
| `App-Private-Subnet-1c` | 5c | `10.75.9.0/24` | `3-tier-app-Private-rt-1c` | NAT C |
| `DB-Private-Subnet-1a` | 5a | `10.75.10.0/24` | `3-tier-db-Private-rt-1a` | NAT A |
| `DB-Private-Subnet-1b` | 5b | `10.75.11.0/24` | `3-tier-db-Private-rt-1b` | NAT B |
| `DB-Private-Subnet-1c` | 5c | `10.75.12.0/24` | `3-tier-db-Private-rt-1c` | NAT C |

### 2. Attach gateways and routes

| Resource | Name | Placement | Action |
|---|---|---|---|
| Internet gateway | `3-tier-igw` | `3-tier-vpc` | Attach to VPC |
| NAT A | `3-tier-1a` | Public-Subnet-1a | Public, zonal, allocate one Elastic IP |
| NAT B | `3-tier-1b` | Public-Subnet-1b | Public, zonal, allocate one Elastic IP |
| NAT C | `3-tier-1c` | Public-Subnet-1c | Public, zonal, allocate one Elastic IP |

1. Create one public route table. Add `0.0.0.0/0 → 3-tier-igw` and associate all three public subnets.
2. Create the NAT gateways and wait for **Available**. Create nine private route tables. Associate one private subnet per table and select the matching NAT ID for `0.0.0.0/0`.
3. Keep `10.75.0.0/16 → local` on all tables. The workshop plan includes NAT defaults for the DB tier too. An isolated DB tier can omit these defaults.

**Route check** — An app server in `10.75.8.0/24` uses NAT B for a public npm registry. It reaches RDS through the more specific local route. Verify both the subnet association and the NAT ID.

### 3. Create the security groups

Create the six groups below in `3-tier-vpc`. Add each inbound rule on the receiving group. Select the caller’s **SG ID** when the source is another group.

| Receiving security group | TCP | Inbound source | Purpose |
|---|---|---|---|
| `jump-server` | 22 | Your public IP `/32` | SSH from your laptop |
| `web-frontend-alb` | 80 | CloudFront origin-facing prefix list | CloudFront to public ALB |
| `Web-srv-sg` | 80 | `web-frontend-alb` | Web traffic and health probes |
| `Web-srv-sg` | 22 | `jump-server` | Optional private SSH |
| `app-Internal-alb-sg` | 80 | `Web-srv-sg` | Nginx to internal ALB |
| `app-Srv-sg` | 4000 | `app-Internal-alb-sg` | Express traffic and health probes |
| `app-Srv-sg` | 22 | `jump-server` | Optional private SSH |
| `DB-srv` | 3306 | `app-Srv-sg` | Application queries |
| `DB-srv` | 3306 | `jump-server` | Temporary MySQL setup from the builder |

**Outbound rules when restricting egress**

| Caller | Allow TCP to |
|---|---|
| Public ALB | `Web-srv-sg` on 80 |
| Web EC2 | `app-Internal-alb-sg` on 80 and required HTTPS destinations on 443 |
| Internal ALB | `app-Srv-sg` on 4000 |
| App EC2 | `DB-srv` on 3306 and required HTTPS destinations on 443 |
| Jump hosts | Packages over HTTPS, optional SSH to private EC2, temporary MySQL access to RDS |

The original lab allowed public HTTP (`0.0.0.0/0`) on the external ALB. For a rebuild, select `com.amazonaws.global.cloudfront.origin-facing` instead. This limits callers to CloudFront infrastructure. [Restrict access to your own distribution](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html) with HTTPS and a private origin header.

Security groups allow replies automatically. The database needs MySQL on 3306 only. Use Session Manager for private EC2 access if you want to omit the optional SSH rules.

### 4. Build the EC2 images

Launch two temporary Amazon Linux 2023 x86_64 instances in public subnets. Assign a public IPv4 address, a key pair and `jump-server`. Connect as `ec2-user`.

| Builder | Shared packages | Additional packages | AMI name |
|---|---|---|---|
| `web-jump-server` | AWS CLI v2, nvm, Node.js 22, npm | Nginx, rsync | `Web-Tier-IAM-IMAGE` |
| `app-jump-server` | AWS CLI v2, nvm, Node.js 22, npm | MySQL-compatible client, PM2 | `APP-Tier-IAM-IMAGE` |

<details>
<summary>Show installation commands for both builders</summary>

Run on both hosts. Inspect the installer before running it.

```bash
sudo dnf install -y git rsync
aws --version || sudo dnf install -y awscli
curl -fsSLo nvm-install.sh https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh
less nvm-install.sh
bash nvm-install.sh
. "$HOME/.nvm/nvm.sh"
nvm install 22
nvm alias default 22
node -v && npm -v
```

Web builder only

```bash
sudo dnf install -y nginx
sudo systemctl enable --now nginx
sudo nginx -t
```

App builder only

```bash
sudo dnf install -y mariadb105
npm install -g pm2
mysql --version || mariadb --version
pm2 --version
```

</details>

Use **EC2 → Instances → Actions → Image and templates → Create image**. Keep private keys and credentials out of the images. Wait for both AMIs to become **Available**. Retain access to the app builder for database setup.

### 5. Create S3 buckets and logging

| Console | Example name | Configure |
|---|---|---|
| S3 | `YOUR-CODE-BUCKET` | Private, versioning enabled. Store releases under `application-code/`. |
| S3 | `YOUR-FLOW-BUCKET` | Private, with a retention lifecycle for network logs |
| CloudTrail → Trails | `my-aws-Account-Activity` | Management events, reads and writes. Select a separate audit bucket or let CloudTrail create it. |
| VPC → Flow logs | `3-tier-flow-logs` | Select `3-tier-vpc`, filter **All**, destination **Amazon S3**, ARN `arn:aws:s3:::YOUR-FLOW-BUCKET/vpc` |

Choose globally unique lowercase bucket names. Keep Block Public Access enabled. Verify delivery by checking the audit and flow log prefixes after generating traffic.

### 6. Create RDS MySQL and the secret

| Setting | Value |
|---|---|
| DB subnet group | `three-subnet-gp-rds` in `3-tier-vpc` |
| Subnets | `DB-Private-Subnet-1a`, `1b` and `1c` in three zones |
| Engine / project identifier | MySQL / `db-test` |
| Example lab sizing | `db.t3.small`, 20 GiB gp3, Single-AZ, Enhanced Monitoring off |
| Access | Public access **No**, `DB-srv`, TCP 3306 |
| Master account | `admin` with a unique, privately stored password |

A subnet group lists eligible networks. Choose a Multi-AZ deployment separately if you need a standby.

Wait for **Available** and copy the endpoint. On the app builder, run `mysql -h YOUR_RDS_ENDPOINT -P 3306 -u admin -p`. Use `mariadb` if that is the client installed.

```sql
CREATE DATABASE IF NOT EXISTS webappdb;
USE webappdb;
CREATE TABLE IF NOT EXISTS transactions (
  id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  amount DECIMAL(10,2),
  description VARCHAR(100)
);
SHOW TABLES;
INSERT INTO transactions (amount, description) VALUES (400.00, 'groceries');
SELECT * FROM transactions;
```

Insert the sample once. The lab used `admin`. For a rebuild, use a dedicated MySQL user with `SELECT`, `INSERT` and `DELETE` on `webappdb.transactions`. Remove temporary jump host access to RDS once setup is complete.

In **Secrets Manager → Store a new secret → Other type of secret**, create `rds-mysql-secret` in `ap-southeast-5`.

| Key | Value |
|---|---|
| `DB_HOST` | RDS endpoint hostname without scheme or port |
| `DB_USER` | MySQL application username |
| `DB_PWD` | Password for that same MySQL user |
| `DB_DATABASE` | `webappdb`, the schema inside `db-test` |

### 7. Create SNS topics and IAM roles

In **SNS → Topics**, create three **Standard** topics. Add an email subscription to each, confirm the emails and test delivery.

| Topic | Event source | Notifications |
|---|---|---|
| `web-tier-sns` | `web-tier-asg` | Web launches, terminations and failures |
| `app-tier-sns` | `app-tier-asg` | App launches, terminations and failures |
| `Cloudwatch-sns` | CloudWatch | Alarm state changes |

In **IAM → Roles → Create role**, select **AWS service → EC2**. Attach the matching instance profile to each template. Use these scoped runtime permissions.

| Role | S3 | Systems Manager | Secrets Manager |
|---|---|---|---|
| `3-tier-web-role` | Read application prefix | `AmazonSSMManagedInstanceCore` | None |
| `3-tier-app-role` | Read application prefix | `AmazonSSMManagedInstanceCore` | `secretsmanager:GetSecretValue` for the exact secret ARN |

<details>
<summary>Show the S3 read policy for both roles</summary>

Replace both bucket placeholders. Only trusted deployers should be able to upload scripts because user data runs them as root.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-CODE-BUCKET",
      "Condition": {
        "StringLike": { "s3:prefix": ["application-code", "application-code/*"] }
      }
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-CODE-BUCKET/application-code/*"
    }
  ]
}
```

For customer-managed encryption keys, grant the appropriate role `kms:Decrypt` and allow access in the key policy. Session Manager also needs a running SSM Agent and outbound connectivity to regional endpoints.

</details>

### 8. Create target groups and load balancers

Create two **instance** target groups in `3-tier-vpc`. Choose IPv4, HTTP and the traffic port for health checks. Expect status 200. Skip manual registration. The ASGs register targets in step 10.

| Tier | Target group | Target port | Health check | Response source |
|---|---|---|---|---|
| Web | `web-tier` | 80 | `/` for homepage or `/health` for a dedicated probe | Nginx |
| App | `app-tier` | 4000 | `/health` | Express |

In **EC2 → Load Balancers → Create Application Load Balancer**, select one subnet per AZ.

| Setting | External web ALB | Internal app ALB |
|---|---|---|
| Name | `external-web-alb` | `app-internal-alb` |
| Scheme | Internet-facing | Internal |
| Placement | Public subnets A, B, C | Private app subnets A, B, C |
| Security group | `web-frontend-alb` | `app-Internal-alb-sg` |
| Listener | HTTP 80 | HTTP 80 |
| Forward action | `web-tier` on port 80 | `app-tier` on port 4000 |
| DNS name used by | CloudFront origin | Nginx `proxy_pass` |

**Why two ports?** Nginx connects to the internal listener on 80. The ALB opens a separate connection to the app on 4000. Its outbound rule and the app’s inbound rule must both allow 4000.

### 9. Prepare and upload the release

If you already have `application-code/`, work from its parent directory. Otherwise start from the upstream application.

```bash
git clone https://github.com/harishnshetty/3-tier-aws-15-services.git
cd 3-tier-aws-15-services
```

| File under `application-code/` | Update before publishing |
|---|---|
| `nginx.conf` | Replace the internal DNS name below. Keep the trailing slash to strip `/api/`. |
| `app-tier/DbConfig.js` | Use `ap-southeast-5` and `rds-mysql-secret`. Match the four keys in step 6. |
| `app.sh` | Replace its embedded S3 bucket too. It downloads `application-code/app-tier/` a second time. |
| `web.sh` | Verify `npm run build` writes to `/home/ec2-user/web-tier/build` and Nginx can read it. |
| `web-tier/src/components/Home/Home.js` | Match the image import to the exact filename and capitalization under `src/assets/`. |

Inside the Nginx `server` block, set the following locations. Replace `INTERNAL_ALB_DNS` with the app ALB hostname.

```nginx
location / {
    root /home/ec2-user/web-tier/build;
    index index.html;
    try_files $uri /index.html;
}

location /health {
    return 200 "ok";
}

location /api/ {
    proxy_pass http://INTERNAL_ALB_DNS:80/;
}
```

Save shell scripts with LF endings. Review both scripts and keep credentials outside the release. Limit recursive permission changes to the release directories so the scripts leave SSH and home directory permissions intact. Upload in Bash.

```bash
aws s3 cp ./application-code/ s3://YOUR-CODE-BUCKET/application-code/ --recursive \
  --exclude "*/node_modules/*" --exclude "*.pem" --exclude "*.env*"
aws s3 ls s3://YOUR-CODE-BUCKET/application-code/
```

**Expected listing** — `app.sh`, `web.sh`, `nginx.conf`, `app-tier/` and `web-tier/` directly inside the prefix.

### 10. Launch templates and Auto Scaling

In **EC2 → Launch Templates**, create a template for each tier. Disable public IP assignment, require IMDSv2 and let the ASG select subnets.

| Template setting | Web | Application |
|---|---|---|
| Name | `web-tier-lt` | `app-tier-lt` |
| AMI | `Web-Tier-IAM-IMAGE` | `APP-Tier-IAM-IMAGE` |
| Instance type used in my lab | `t3.micro` | `t3.micro` |
| Security group | `Web-srv-sg` | `app-Srv-sg` |
| IAM instance profile | `3-tier-web-role` | `3-tier-app-role` |
| Startup | Build React and restart Nginx | Install dependencies and start Express under PM2 |

Paste the matching script under **Advanced details → User data**. Replace `YOUR-CODE-BUCKET` in both templates and in `app.sh`.

<details>
<summary>Show web-tier-lt user data</summary>

```bash
#!/bin/bash
set -euo pipefail
exec > >(tee -a /var/log/user-data.log | logger -t user-data -s 2>/dev/console) 2>&1
command -v aws >/dev/null || dnf install -y awscli
DIR=/home/ec2-user/application-code
mkdir -p "$DIR"
aws s3 cp s3://YOUR-CODE-BUCKET/application-code/ "$DIR/" --recursive
cd "$DIR"
chmod +x web.sh
./web.sh
```

</details>

<details>
<summary>Show app-tier-lt user data</summary>

```bash
#!/bin/bash
set -euo pipefail
exec > >(tee -a /var/log/user-data.log | logger -t user-data -s 2>/dev/console) 2>&1
command -v aws >/dev/null || dnf install -y awscli
DIR=/home/ec2-user/application-code
mkdir -p "$DIR"
aws s3 cp s3://YOUR-CODE-BUCKET/application-code/ "$DIR/" --recursive
cd "$DIR"
chmod +x app.sh
./app.sh
```

</details>

Create the app ASG first, then the web ASG. Select **Attach to an existing load balancer** and choose the matching target group.

| ASG setting | Web | Application |
|---|---|---|
| Name | `web-tier-asg` | `app-tier-asg` |
| Template | `web-tier-lt` | `app-tier-lt` |
| Subnets | Web private A, B, C | App private A, B, C |
| Target group | `web-tier` | `app-tier` |
| Target tracking | Average CPU 60% | Average CPU 60% |
| SNS | `web-tier-sns` | `app-tier-sns` |
| Propagated Name tag | `web-asg` | `app-tier-asg` |

| Capacity per ASG | Minimum | Desired | Maximum |
|---|---:|---:|---:|
| Small lab example | 1 | 1 | 2 |
| Original workshop example | 3 | 3 | 6 |

My console showed one running target per tier during testing. Three eligible subnets provide placement options. A single target leaves no spare instance during an outage.

Enable load balancer health checks and allow enough grace time for installation and startup. Verify **InService** in each ASG and **Healthy** in each target group.

**Deploying changes** — After an S3-only update, refresh the affected ASG with **Skip matching disabled**. For AMI or user data changes, select the new template version first. A refresh needs working outbound connectivity and application dependencies.

### 11. Connect the domain and CloudFront

| Order | Service | Configuration |
|---|---|---|
| 1 | Route 53 | Create a public hosted zone for `sleepingpolarbear.space`. Copy the four NS values. |
| 2 | Hostinger | Set the domain’s custom nameservers to the four AWS values. Preserve any existing mail records during migration. |
| 3 | ACM | In **us-east-1**, request a public certificate covering `sleepingpolarbear.space`. Create the validation CNAME in Route 53 and wait for **Issued**. Keep the CNAME for renewal. |
| 4 | CloudFront | Choose **Elastic Load Balancer** and select the external ALB hostname. Leave origin path blank. The lab used **HTTP only, port 80**. |
| 5 | CloudFront | Add `sleepingpolarbear.space` as an alternate domain name. Attach the issued certificate. Redirect viewers to HTTPS on every behavior. |
| 6 | WAF | Associate a CloudFront web ACL under **Security**. Check which rules count requests and which block them. |
| 7 | Route 53 | After the distribution deploys, create a root **A Alias to CloudFront**. Leave the name blank, use simple routing and set evaluate target health to No. Add AAAA if IPv6 is enabled. |

Before switching DNS in step 7, configure all three behaviors against the external ALB.

| Path | Cache policy | Allowed methods | Origin request policy |
|---|---|---|---|
| `/static/*` | `CachingOptimized` | GET, HEAD | None required |
| `/api/*` | `CachingDisabled` | GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE | `AllViewer` |
| Default `*` | `UseOriginCacheControlHeaders` | GET, HEAD | None required for homepage |

**DNS issue I resolved** — The initial root Alias pointed directly to the HTTP-only ALB. HTTP worked and HTTPS timed out. I changed the Alias to CloudFront while keeping the external ALB as the origin. For end-to-end TLS, add a regional certificate and HTTPS listener on the origin before switching the origin policy.

### 12. Verify the deployment

| Layer | Check | Expected result |
|---|---|---|
| DNS | `nslookup -type=NS sleepingpolarbear.space 8.8.8.8` | Four Route 53 nameservers |
| Viewer HTTPS | `curl -I https://sleepingpolarbear.space/` | Valid TLS and CloudFront headers |
| Edge cache | Request the current JS bundle twice, checking `X-Cache`, `Age` and `X-Amz-Cf-Pop` | A repeat hit at the same edge |
| Web | `sudo nginx -t` and `curl -i http://localhost/health` on web EC2 | Valid config and 200 |
| App | `pm2 status` as `ec2-user` and `curl -i http://localhost:4000/health` | Stable process and 200 |
| API | `curl -I https://sleepingpolarbear.space/api/transaction` | HTTP 200 with no cached transaction response |
| Persistence | Add a synthetic row, reload and compare against `SELECT * FROM webappdb.transactions;` | The row persists |

### 13. Monitor and control costs

| Console | What to configure or inspect |
|---|---|
| CloudWatch → Alarms | Select EC2 `CPUUtilization` by Auto Scaling group. Example alert above 80% for two consecutive five-minute periods to `Cloudwatch-sns`. Leave target-tracking alarms managed by Auto Scaling. |
| CloudWatch → ApplicationELB | For each ALB and target group, alarm on maximum `UnHealthyHostCount` of at least 1 for two consecutive minutes. |
| SNS | Confirm the email subscriptions and test each topic. |
| CloudTrail and VPC Flow Logs | Check management events for configuration changes and accepted or rejected network flows for connectivity issues. |
| EC2 | Inspect `/var/log/user-data.log` and `/var/log/cloud-init-output.log` for incomplete deployments. |

**Teardown** — Preserve required data and repoint or remove DNS before retiring the origin. Remove unused ASGs, load balancers and databases. Delete unused NAT gateways and release their Elastic IPs. Review remaining volumes, snapshots, log storage, WAF and distribution charges in Billing.
