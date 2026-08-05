# Placement Portal — Production AWS Infrastructure

A full-stack MERN application (student placement tracking system) deployed on a highly available, zero-trust AWS network — separating public entry points from private compute and database layers entirely.

![AWS Production Systems Architecture](./images/placement-portal-arichecture.png)

**Live:** `https://placementportal.bhanuprakash.me`

## What it does

Users hit the site via CloudFront + Route 53. Static assets (HTML/CSS/JS) are served directly from S3; API requests (`/api/*`) are routed through an Application Load Balancer to two Node.js/Express servers running in **private subnets**, which talk to a MongoDB Atlas cluster over a whitelisted, encrypted connection.

## Architecture

**Edge & routing**
- Route 53 (DNS) → CloudFront (CDN + TLS) → splits traffic:
  - Static assets → S3 (private, OAC-protected)
  - `/api/*` → Application Load Balancer → EC2 backend

**Network**
- Custom VPC (`10.0.0.0/16`) across 2 Availability Zones
- Public subnets: host the ALB only
- Private subnets: host the EC2 app servers — no public IP, no direct internet exposure
- NAT Gateway: lets private servers reach the internet (npm installs, MongoDB Atlas) without accepting inbound connections

**Compute**
- 2x EC2 instances (`t3.micro`), one per AZ, running Node.js/Express under PM2 (auto-restarts on crash)
- Managed via **AWS Systems Manager Session Manager** — no SSH keys, no open port 22, no bastion host

**Security**
- ALB security group: only port 80/443 open to the internet
- Backend security group: port 5000 only accepts traffic *from the ALB's security group* — direct access is blocked even from inside the VPC
- MongoDB Atlas: IP-whitelisted to the NAT Gateway's static Elastic IP only
- Passwords hashed before storage (bcrypt)

**Database**
- MongoDB Atlas cluster (AWS-hosted, same region as the app for low latency)
- Collections: `students`, `companies`, `jobs`, `applications`, `admins`

## Key design decisions

- **Zero-trust between layers** — every hop (CloudFront → ALB → EC2 → DB) only trusts the specific security group or IP in front of it, not "anywhere in the VPC."
- **SSM Session Manager over SSH** — removes an entire class of brute-force/key-management risk since port 22 is never open.
- **Multi-AZ EC2 + PM2** — if one instance or AZ fails, the other keeps serving; PM2 handles process-level crashes independently.

## Challenges solved

- **Private subnet had no internet route** → fixed by routing `0.0.0.0/0` through a NAT Gateway, so servers could `npm install` and reach MongoDB Atlas without being publicly reachable.
- **MongoDB connection timeouts** → traced to Atlas rejecting un-whitelisted IPs; resolved by whitelisting the NAT Gateway's static Elastic IP.
- **CloudFront routing static vs. dynamic content** → configured separate cache behaviors so `/api/*` bypasses caching entirely while static assets stay cached at the edge.

## Stack

`AWS VPC` `EC2` `Application Load Balancer` `S3` `CloudFront` `Route 53` `ACM` `IAM` `Systems Manager` `Node.js` `Express` `MongoDB Atlas` `PM2`
