# DEMO: Auto Scaling
Region: Mumbai (`ap-south-1`)
**Cost:** NAT gateway, ALB, 2 to 4 EC2 and public IPs cost money every hour. Delete everything after recording.
**You need:** IAM role `ec2-ssm-role` with `AmazonSSMManagedInstanceCore`.
## 1. Start from the ALB lab
You need `web-vpc`, `alb-sg`, `web-sg`, `web-tg` and `web-alb`.
- **You kept the ALB lab:** `web-tg`, Targets, deregister `web-1` and `web-2`. Then terminate both EC2.
- **You deleted it:** in `elb_01_alb_demo.md` do steps 1, 2, 4 and 5 again. In step 4 do not register any server.

Then `web-tg`, Attributes, Edit: deregistration delay (draining interval) `30` seconds. The default is 300. This makes the demo faster.
## 2. Launch template
EC2 console, Launch Templates, Create launch template:
| Field | Value |
|---|---|
| Name | `web-lt` |
| AMI | Amazon Linux 2023 |
| Instance type | `t3.micro` |
| Key pair | None |
| Subnet | Don't include in launch template. The group decides this |
| Security group | `web-sg` |
| IAM instance profile (Advanced details) | `ec2-ssm-role` |
| Detailed CloudWatch monitoring (Advanced details) | Enable. CPU data comes every 1 minute, not every 5 |

User data:
```bash
#!/bin/bash
dnf install -y nginx
echo "<h1>Hello from $(hostname -f)</h1>" > /usr/share/nginx/html/index.html
systemctl enable --now nginx
```
## 3. Auto Scaling group
EC2 console, Auto Scaling Groups, Create Auto Scaling group:
1. Name `web-asg`, template `web-lt`. Next.
2. VPC `web-vpc`, the two private subnets. Next.
3. Attach to an existing load balancer, choose target group `web-tg`.
4. Turn on Elastic Load Balancing health checks. Grace period `180` seconds. Next.
5. Desired `2`, min `2`, max `4`.
6. Target tracking scaling policy: Average CPU utilization, target `50`.
7. Additional settings: default instance warmup `120` seconds. Turn on group metrics collection. Next.
8. Skip notifications. Tag: `Name` = `web-asg`.
9. Create Auto Scaling group.
## 4. Check
- `web-asg`, Activity: 2 launches. You did not click Launch.
- `web-tg`, Targets: 2 Healthy, after some minutes.
- Open `http://ALB-DNS-NAME` and refresh: two server names.
## 5. Kill a server
1. EC2, select one `web-asg` server, Instance state, Terminate.
2. Refresh the website: the other server answers.
3. `web-asg`, Activity: a new server is launching.
## 6. Kill only the app
Use a server that is more than 3 minutes old. In the grace period the group ignores a bad health check.

EC2, Connect, Session Manager:
```bash
sudo systemctl stop nginx
```
- EC2 console: still Running.
- `web-tg`, Targets: Unhealthy.
- `web-asg`, Activity: the server is replaced. The reason says that it failed an ELB health check.
## 7. Fake sale
Wait until 2 servers are healthy. Run this on both servers, because the group looks at the average:
```bash
nproc                                  # t3.micro has 2 vCPU
yes > /dev/null &                      # keeps vCPU 1 busy
yes > /dev/null &                      # keeps vCPU 2 busy
top                                    # CPU near 100%, press q to quit
```
- CloudWatch, Alarms: the high alarm goes to In alarm after some minutes.
- `web-asg`, Activity: desired goes to 4.
- Instance management: 4 servers.

Stop the load on both servers:
```bash
pkill yes
```
Later it goes back to 2, slowly, about 15 minutes. Cut the recording.
## 8. Cleanup, in this order
1. Delete `web-asg` first. It terminates its servers. If you delete the EC2 first, they come back.
2. `web-alb`, then `web-tg`.
3. Launch template `web-lt`.
4. NAT gateway. Wait until it is deleted, then release the Elastic IP.
5. VPC `web-vpc`.
## If something fails
| You see | Check |
|---|---|
| Servers are launched and terminated again and again | The app is not ready in the grace period, or `web-sg` does not allow 80 from `alb-sg` |
| nginx is not installed | The NAT gateway route is missing in the private route table |
| nginx is stopped, but no replacement | ELB health checks are off, or the server is less than 3 minutes old |
| CPU is 100% but no new server | The load is on only one server, or the group is already at max |
| Error about the subnet or security group | A subnet is saved in the template, or `web-sg` is from another VPC |

**Hide in the video:** account ID, ALB DNS name, instance IDs.
