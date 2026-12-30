# DEMO: AWS Load Balancer

Region: Mumbai (`ap-south-1`)

**Cost:** NAT gateway, ALB, 2 EC2, public IPs and CloudWatch log ingestion cost money every hour. Delete everything after recording.

**You need:** IAM role `ec2-ssm-role` with `AmazonSSMManagedInstanceCore`.

## Flow

```mermaid
flowchart LR
  U[Internet] --> IGW[Internet gateway]
  IGW --> ALB[web-alb<br/>public subnets]
  ALB -->|/| TG[web-tg]
  ALB -->|/api/*| API[api-tg]
  TG --> W1[web-1 private]
  TG --> W2[web-2 private]
  API --> W2
  W1 -.->|nginx install| NAT[NAT gateway]
  W2 -.-> NAT
  ALB -.->|access logs| CW[(CloudWatch Logs)]
```

## 1. VPC

VPC console, Create VPC, VPC and more:

| Field | Value |
|---|---|
| Name | `web` |
| IPv4 CIDR | `10.0.0.0/16` |
| Availability Zones | 2 |
| Public subnets | 2 |
| Private subnets | 2 |
| NAT gateways | In 1 AZ |
| VPC endpoints | None |

The NAT gateway is needed because the private EC2s download nginx.

## 2. Two security groups

EC2 console, Security Groups, Create. VPC `web-vpc` for both.

| Name | Inbound | Source |
|---|---|---|
| `alb-sg` | HTTP 80 | `0.0.0.0/0` |
| `web-sg` | HTTP 80 | `alb-sg` (type sg and choose it) |

## 3. Two EC2 servers

EC2 console, Launch instances, two times:

| Field | web-1 | web-2 |
|---|---|---|
| AMI | Amazon Linux 2023 | Amazon Linux 2023 |
| Type | t3.micro | t3.micro |
| Key pair | Proceed without a key pair | Proceed without a key pair |
| Subnet | private subnet 1 | private subnet 2 |
| Public IP | Disable | Disable |
| Security group | `web-sg` | `web-sg` |
| IAM instance profile | `ec2-ssm-role` | `ec2-ssm-role` |

Advanced details, User data:

```bash
#!/bin/bash
dnf install -y nginx
echo "<h1>Hello from $(hostname -f)</h1>" > /usr/share/nginx/html/index.html
systemctl enable --now nginx
```

## 4. Target group

EC2 console, Target Groups, Create target group:

- Target type Instances, name `web-tg`
- HTTP, port 80, IPv4, VPC `web-vpc`
- Health checks: HTTP, path `/`
- Advanced health check settings: healthy threshold 2, interval 10 seconds

The defaults are 5 and 30 seconds. We make it faster only for the demo.

Next, select both servers, Include as pending below, Create target group.

## 5. Load balancer

EC2 console, Load Balancers, Create load balancer, Application Load Balancer:

- Name `web-alb`, Internet-facing, IPv4
- VPC `web-vpc`, both Availability Zones, the two public subnets
- Security groups: remove `default`, add `alb-sg`
- Listener HTTP 80, default action: forward to `web-tg`

Create load balancer. Wait for Active, some minutes.

## 6. Test

1. `web-tg`, Targets: both Healthy.
2. Copy the DNS name of the ALB. Open `http://DNS-NAME`.
3. Refresh many times: the server name changes.
4. Try to open an EC2 directly: it has no public IP.

## 7. VPC Reachability Analyzer

Step 6 showed that an EC2 cannot be opened directly. Reachability Analyzer shows the reason, without sending any traffic.

VPC console, Reachability Analyzer, Create and analyze path:

| Field | Value |
|---|---|
| Name | `igw-to-web-1` |
| Source type | Internet gateway |
| Source | the IGW of `web-vpc` |
| Destination type | Instances |
| Destination | `web-1` |
| Protocol | TCP |
| Destination port | 80 |

Create and analyze path. Wait for the analysis to finish.

- Result: **Not reachable**. `web-1` is in a private subnet and has no public IP, so a packet from the internet gateway cannot get to it.
- Open the explanation. It names the component that blocks the path (the route table or the missing public IP).

Now run the same path with the ALB as destination:

| Field | Value |
|---|---|
| Name | `igw-to-alb` |
| Source type | Internet gateway |
| Destination type | Network interfaces |
| Destination | one network interface of `web-alb` (description starts with `ELB app/web-alb`) |
| Protocol | TCP |
| Destination port | 80 |

Result: **Reachable**. The ALB sits in public subnets and `alb-sg` allows 80. The ALB is the only way in, which is the point of this design.

Each analysis costs a small fee. Delete the saved paths in the cleanup.

## 8. Turn on access logs to CloudWatch Logs

No S3 bucket and no bucket policy are needed. The ALB sends logs straight to CloudWatch Logs through the logging integration.

1. EC2 console, Load Balancers, open `web-alb`.
2. Open the **Integrations** tab (not Attributes. Attributes is the old S3 method).
3. Under CloudWatch Logs, turn on **Access logs**. Optionally turn on Connection logs and Health check logs too.
4. Create a new log group or choose one (for example `/aws/elb/web-alb`). Save.

Use an admin user for the demo. The console creates the log delivery for you. For the exact permissions, see [Enable logging from AWS services](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AWS-logs-and-resource-policy.html).

Records arrive as JSON, usually within a few minutes. Open the website a few times, then check CloudWatch console, Logs, your log group. Streams are named `ALB_Access_Logs/app/web-alb/...`.

Docs: [CloudWatch Logs for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-logs.html).

## 9. Stop the servers

### A. Stop web-1

EC2, `web-1`, Connect, Session Manager:

```bash
sudo systemctl stop nginx        # the app stops, the EC2 is still running
```

- EC2 console: `web-1` is still Running.
- `web-tg`, Targets: `web-1` becomes Unhealthy.
- Refresh the website: only `web-2` answers. No error.

### B. Bring it back

```bash
sudo systemctl start nginx
```

`web-1` is Healthy again.

### C. Stop both (see a 502)

Run the stop command on `web-1` and `web-2`. Refresh the website: 502 Bad Gateway.

When every server is unhealthy, the ALB still sends requests to them. nginx is stopped, so you see 502.

Start nginx on both again.

## 10. Path rule

On `web-2`, Session Manager:

```bash
sudo mkdir -p /usr/share/nginx/html/api
echo "<h1>API server</h1>" | sudo tee /usr/share/nginx/html/api/index.html
```

Create one more target group: `api-tg`, HTTP 80, health check path `/api/`, healthy threshold 2, interval 10. Register only `web-2`.

`web-alb`, Listeners and rules, open `HTTP:80`, Add rule:

- Condition: Path `/api/*`
- Action: forward to `api-tg`
- Priority `10`. Create.

Open `http://DNS-NAME/api/`: always API server.
Open `http://DNS-NAME/`: both servers, like before.

## 11. Read the logs in CloudWatch

CloudWatch console (Mumbai), Logs, Log Analytics (or Logs Insights). Select your ALB log group.

Live Tail: open the website and watch requests appear.

Last requests (time, client, URL, ALB code, server code, seconds):

```
SOURCE logGroups()
| filterIndex @data_source_name in ["aws_alb"]
| filterIndex @data_source_type in ["access"]
| fields time, client_ip, request_line, elb_status_code, target_status_code, target_processing_time
| sort time desc
| limit 20
```

Only the errors (the 502 from step 9):

```
SOURCE logGroups()
| filterIndex @data_source_name in ["aws_alb"]
| filterIndex @data_source_type in ["access"]
| filter elb_status_code >= 500
| fields time, request_line, elb_status_code, target_status_code
| sort time desc
```

If `target_status_code` is `-`, the ALB got no answer from the server.

Health check logs show each probe (`status` is `FAIL` for the stopped nginx):

```
SOURCE logGroups()
| filterIndex @data_source_name in ["aws_alb"]
| filterIndex @data_source_type in ["health_check"]
| filter status = "FAIL"
```

The request line shows the ALB DNS name, so blur it.

Field names come from [this AWS blog post](https://aws.amazon.com/blogs/mt/analyze-application-load-balancer-logs-with-amazon-cloudwatch-logs/). If a query returns nothing, open one log event and use the field names you see there.

## 12. Cleanup

First, for both: `web-alb`, Integrations, turn off the CloudWatch Logs delivery. Then delete the log group.

Recording Auto Scaling today? Delete only `web-1`, `web-2`, the `/api/*` rule and `api-tg`. Keep the rest.

Finished? Delete in this order:

1. `web-alb`, then `web-tg` and `api-tg`
2. Terminate `web-1` and `web-2`
3. NAT gateway. Wait until it is deleted, then release the Elastic IP
4. Reachability Analyzer paths `igw-to-web-1` and `igw-to-alb`
5. VPC `web-vpc`

## If something fails

| You see | Check |
|---|---|
| The page keeps loading | `alb-sg` allows 80. The ALB is in public subnets. Use `http://`, not `https://` |
| 502 | nginx is not running on the EC2 |
| 503 | No servers in the target group |
| 504 | `web-sg` does not allow 80 from `alb-sg` |
| nginx is not installed | The EC2 started before the NAT gateway was ready. Terminate it and launch again |
| Session Manager does not connect | Role `ec2-ssm-role` is missing, or there is no NAT gateway |
| Cannot turn on CloudWatch Logs in Integrations | Your user lacks the log delivery permissions, or the Region is not Mumbai |
| No log events | Wait a few minutes and open the website some times. Check the log group in the same Region |
| Reachability Analyzer shows Not reachable for the ALB | Check `alb-sg` allows 80, the subnet route table has a route to the IGW, and you chose an ALB network interface |

## Hide in the video

Account ID, ALB DNS name, instance IDs, log group name, client IPs in the logs.
