# Cloud-Support-Ticket-Simulation-EC2-Web-Server-Incident-Playbook
Deployed an Amazon Linux (t3.micro) EC2 web server and simulated three real-world incidents (Website Down / Service Outage, Disk Full, High CPU). Diagnosed using systemd, logs, and CloudWatch; applied fixes (service restart, log rotation, EBS resize, process kill); configured CloudWatch alarms + SNS; and documented remediation playbooks.

Prerequisites :
*AWS account with permissions to create EC2, SNS, CloudWatch, and modify EBS volumes
*SSH key pair (private key on your local machine)
*Local terminal (Linux/macOS/WSL)
*Region selected for resources

Setup & Baseline Commands (Run on your local terminal and on the EC2 instance where noted)
1) Launch EC2 (Console)`Launch an Amazon Linux 2 AMI, instance type t3.micro
Key pair: your key
Security Group sg-support inbound rules:
SSH (22) — Source: YOUR_IP
HTTP (80) — Source: 0.0.0.0/0
Storage: default 8 GB (gp2/gp3)

2) Connect via SSH (local terminal)
ssh -i ~/.ssh/YOUR-KEY-NAME.pem ec2-user@EC2_PUBLIC_IP

4) Install and start Apache (on EC2)
sudo yum update -y
sudo yum install -y httpd
echo "<html><body><h1>Support Play Project</h1><p>EC2 live</p></body></html>" | sudo tee /var/www/html/index.html
sudo systemctl start httpd
sudo systemctl enable httpd
# verify
curl -I http://localhost

1 - INCIDENT A — Website Down (Service Stopped)

Reproduce (break):
sudo systemctl stop httpd
Diagnose (commands):
# service status
sudo systemctl status httpd --no-pager
# view recent logs
sudo journalctl -u httpd --no-pager -n 50
# check from server
curl -I http://localhost
# check from local machine
curl -I http://EC2_PUBLIC_IP
Fix (commands):
sudo systemctl start httpd
sudo systemctl enable httpd   # ensures service starts on reboot
systemctl status output (stopped vs running)
journalctl log snippet showing error or reason
Screenshot of Security Group (if relevant)
<img width="1543" height="807" alt="image" src="https://github.com/user-attachments/assets/f3e9748f-ac3f-491c-99b9-2f227a115a76" />
<img width="1102" height="596" alt="image" src="https://github.com/user-attachments/assets/1521d97c-15ea-4a77-a297-79403193dd1e" />
<img width="796" height="117" alt="image" src="https://github.com/user-attachments/assets/a30e73c2-9592-48fb-a081-53b86d728dbd" />

INCIDENT B — Disk Full (EBS root near 100%)

Reproduce (break): create a large test file
# create a 4GB file to fill disk (example)
sudo fallocate -l 4G /var/tmp/fillfile.img
# confirm disk usage
df -h
Diagnose (commands):
df -h
sudo du -sh /var/log/* | sort -h
# check inodes
df -i
Quick Fix (support-level):
# truncate large log(s) safely
sudo truncate -s 0 /var/log/messages
sudo truncate -s 0 /var/log/cloud-init.log
# remove test file
sudo rm /var/tmp/fillfile.img
# verify
df -h
Resize EBS (when required)
Console steps: EC2 → Elastic Block Store → Volumes → Select root volume → Actions → Modify volume → set new size (e.g., 16 GB) → Modify
Commands (on instance) after console modify:
# install helper if needed
sudo yum install -y cloud-utils-growpart
sudo growpart /dev/xvda 1
# if filesystem xfs (common on Amazon Linux 2)
sudo xfs_growfs -d /
# if ext4
# sudo resize2fs /dev/xvda1
# verify
df -h
What to capture:
df -h before/after
du -sh /var/log/* output
Commands used and timestamps
<img width="807" height="509" alt="image" src="https://github.com/user-attachments/assets/42aa81d4-b713-4081-8f03-68006e5c45d7" />



INCIDENT C — High CPU Usage (Server Slow)
Reproduce (break): run a CPU-consuming process
# simple busy loop in background
yes > /dev/null &
<img width="816" height="520" alt="image" src="https://github.com/user-attachments/assets/3fa1526e-801b-4013-b4ae-d474054d4dff" />
# note the PID printed by shell or find it
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head
Diagnose (commands):
top -b -n1 | head -20
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head

# check web server logs
sudo journalctl -u httpd -n 50
# check CloudWatch metric (from console)
Immediate Fix (support-level):
# kill runaway process (replace <PID>)
sudo kill -9 <PID>
# restart web server if necessary
sudo systemctl restart httpd

Longer-term fixes to mention in report:
*Enable caching or tune app
*Vertical scaling (change instance type)
*Auto Scaling with load balancer (future step)
*Block malicious IPs or use WAF

>Monitoring (CloudWatch + SNS quick steps)
Create SNS topic & subscribe email (Console)
Console → Amazon SNS → Topics → Create topic → Name: support-alerts
Create subscription: Protocol = Email, Endpoint = you@yourmail.com
Confirm subscription via email
Create a CloudWatch alarm (StatusCheck or CPU)
Console → CloudWatch → Alarms → Create alarm
Select metric: EC2 → Per-Instance Metrics → choose StatusCheckFailed or CPUUtilization for your instance
Set threshold (e.g., StatusCheckFailed > 0 or CPU >= 80%)
Action: send to SNS topic support-alerts
Create alarm and test by reproducing incident.
<img width="1917" height="832" alt="image" src="https://github.com/user-attachments/assets/6bd975f4-8fc5-4ae4-b13e-5a513648dd07" />
<img width="1919" height="818" alt="image" src="https://github.com/user-attachments/assets/24d0d519-75c4-4456-bb16-d452fde8473b" />
<img width="1919" height="828" alt="image" src="https://github.com/user-attachments/assets/38c17a5c-804d-44b8-ae50-8d7e2ff81236" />






Resume blurb
