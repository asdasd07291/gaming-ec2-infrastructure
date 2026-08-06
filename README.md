# Gaming EC2 Infrastructure - Project 1

## ✓ Status: FULLY WORKING AND TESTED

---

## Architecture Overview

### Infrastructure Components
- **VPC**: 10.0.0.0/16 (Sydney ap-southeast-2)
- **Subnets**: 5 subnets across 2 AZs
  - Bastion: 10.0.1.0/24
  - Game Server A: 10.0.2.0/24
  - Game Server B: 10.0.3.0/24
  - Load Balancer A: 10.0.4.0/24
  - Load Balancer B: 10.0.5.0/24
- **Internet Gateway**: project-igw
- **Route Table**: 10.0.0.0/16 → local, 0.0.0.0/0 → IGW

### Load Balancer (ALB)
- **Name**: gaming-alb
- **Status**: Active ✓
- **DNS**: gaming-alb-1378444430.ap-southeast-2.elb.amazonaws.com
- **Availability Zones**: 2 AZs for high availability
- **Health Checks**: Passing 2/2 instances ✓

### Auto Scaling Group (ASG)
- **Name**: gaming-asg
- **Min**: 2 instances (always running)
- **Max**: 4 instances (during spikes)
- **Desired**: 2 (normal load)
- **Launch Template**: Ubuntu 24.04 LTS, t3.micro
- **User Data**: Auto-installs Apache2 with custom page

### Instances
- **Bastion Host**
  - Instance: i-0a88def9cd9bf93ef
  - Public IP: 16.176.173.66
  - Status: Running, 3/3 checks passed ✓
  
- **Game Server 1**
  - Instance: i-00dca935
  - Private IP: 10.0.2.104
  - Status: Running, 3/3 checks passed ✓
  - Health: Healthy ✓
  
- **Game Server 2**
  - Instance: i-0ad3cad7
  - Private IP: 10.0.3.82
  - Status: Running, 3/3 checks passed ✓
  - Health: Healthy ✓

### Security Groups
- **bastion-sg**: SSH (22) + HTTP (80)
- **game-sg**: HTTP (80) from ALB only
- **alb-sg**: HTTP (80) from internet

---

## Testing Results ✓

### Load Balancer Test (Windows PowerShell)

Request 1: Game Server 10.0.2.104 (HTTP 200) ✓
Request 2: Game Server 10.0.3.82 (HTTP 200) ✓
Request 3: Game Server 10.0.2.104 (HTTP 200) ✓

✓ ALB alternates between servers (round-robin)
✓ Both servers responding
✓ Apache installed and working


### SSH via Bastion

✓ Connected to bastion (16.176.173.66)
✓ Curl from bastion to ALB working
✓ Apache status: Active (running)


### Target Group Health

Total targets: 2
Healthy: 2 ✓
Unhealthy: 0


---

## Problems Found & Solutions

### Problem 1: Empty User Data
- **Issue**: Instances launched without Apache
- **Solution**: Add Apache installation script to launch template
```bash
#!/bin/bash
apt update
apt install -y apache2
systemctl start apache2
systemctl enable apache2
echo "<h1>Game Server $(hostname -I)</h1>" > /var/www/html/index.html
```

### Problem 2: No Public IPs on Subnets
- **Issue**: Instances couldn't download packages from internet
- **Solution**: Enable auto-assign public IPv4 on all 5 subnets

### Problem 3: No Internet Route
- **Issue**: Subnets had no path to internet gateway
- **Solution**: Create route table with 0.0.0.0/0 → IGW route

### Problem 4: Too Many Old Instances
- **Issue**: 10+ instances from failed attempts wasting credits
- **Solution**: Delete all old resources before rebuilding

### Problem 5: SSH Key Path Issues
- **Issue**: Wrong username in path (Anup vs sdanu)
- **Solution**: Use correct path: C:\Users\sdanu\Downloads\gaming.pem
- **Fix permissions**: `icacls gaming.pem /inheritance:r /grant:r "%USERNAME%:F"`

### Problem 6: Bastion Missing SSH Key
- **Issue**: Couldn't SSH from bastion to game servers
- **Solution**: Copy key to bastion using scp

---

## Key Lessons

✓ User data scripts are critical - automate everything
✓ Always enable public IPs on subnets for internet access
✓ Route tables must have IGW route for internet connectivity
✓ Clean up old resources before rebuilding
✓ Test incrementally - verify each component
✓ Check security group rules - they control all traffic
✓ Health checks reveal real issues quickly
✓ Use correct file paths on Windows (include full username)

---

## How It Works

1. User → ALB DNS name
2. ALB → Health checks game servers
3. ALB → Routes to healthy server (round-robin)
4. Server → Apache returns HTML with server IP
5. Response → User sees which server served them

---

## Auto-Scaling

- Monitor: CPU, network traffic
- Scale Up: Launch new instances (up to 4)
- Scale Down: Terminate instances (down to 2)
- Min Always: 2 servers = high availability

---

## Infrastructure Diagram

Internet
↓
[ALB: gaming-alb]
↓
[Target Group: 2/2 Healthy]
├─→ Server 1: 10.0.2.104 (Apache ✓)
└─→ Server 2: 10.0.3.82 (Apache ✓)

[Bastion: 16.176.173.66] → SSH access

All in VPC: 10.0.0.0/16 (2 AZs)
All with internet via IGW


---

## Status

✓ Instances healthy
✓ ALB active & distributing traffic
✓ Health checks passing
✓ Apache installed & running
✓ SSH via bastion working
✓ High availability across 2 AZs

**READY FOR PRODUCTION**

---

## Future Improvements

- [ ] CloudWatch dashboards & alarms
- [ ] Auto-scaling based on metrics
- [ ] HTTPS/SSL support
- [ ] CI/CD pipeline
- [ ] Database backend (RDS)
- [ ] Logging to CloudWatch
- [ ] Infrastructure as Code (Terraform)
- [ ] Route53 DNS
- [ ] ElastiCache for caching
- [ ] S3 for game assets

---

Author: Anup Sutradhar
Date: August 7, 2026
