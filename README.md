# 🌐 Production Infrastructure Engineering & Network Architecture

This repository showcases a highly available, fault-tolerant, and secure cloud networking environment engineered on AWS to support an enterprise MERN stack backend application (`placement-portal/backend/`). The network is designed using a strict **Zero-Trust Network Architecture (ZTNA)** model, entirely separating public-facing entry points from private database runtimes.

---

## 📐 Unified Production Systems Architecture

The entire request-response lifecycle and structural layout of the deployment are mapped out below:

![AWS Production Systems Architecture: Placement Portal](./images/placement-portal-arichecture.png)

### 🔄 Traffic Lifecycle & Cross-Component Integration
1. **Edge Resolution:** Global internet clients target `placementportal.bhanuprakash.me` via encrypted **HTTPS (Port 443)** sessions. **AWS Route 53** handles DNS resolution, routing edge traffic to **Amazon CloudFront**.
2. **Static vs. Dynamic Content Decoupling:** 
   * **Static Assets:** Client-side interface files (`HTML, CSS, JS`) are offloaded completely at the edge to an **Amazon S3 Bucket** (`placement-portal/frontend/`).
   * **Dynamic API Paths:** Server-bound routes (`/api/*`) bypass the storage layers and drop down directly through the **AWS Internet Gateway (IGW)** to the compute plane.
3. **Symmetric Load Balancing:** Dynamic requests hit the **Application Load Balancer (ALB)**, which acts as the perimeter shield. The ALB acts as a reverse proxy, translating incoming public connections into internal **HTTP Port 5000 Proxy** requests distributed across private subnets.
4. **Resilient Compute Engines:** Two decoupled **Amazon EC2 Instances** process API logic inside distinct, isolated physical availability zones (**us-east-1a** and **us-east-1b**). Processes run under local **PM2 Process Managers** using `ecosystem.config.js` arrays to prevent application teardowns under sustained load.
5. **Decoupled Persistent Data Tier:** The compute servers read and write records securely over a point-to-point **Mongoose Egress / TLS** tunnel connecting directly to a remote, managed **MongoDB Atlas Cluster**.

---

## 🗺️ AWS Structural Network Topology (Resource Mapping)

The layout below illustrates how subnets, routing engines, and gateways are interconnected inside the custom VPC:

![AWS Custom VPC Resource Map](./images/resource-map.png)

### 1. Isolated Virtual Private Cloud (VPC) Core
The framework relies on a dedicated network perimeter allocating dedicated blocks to separate web-facing ingress layers from protected compute systems.

![PlacementPortal Custom VPC](./images/VPC.png)

*   **Network Isolation:** Provisioned a dedicated virtual network `vpc-00a4f731e3c6ae031` named `PlacementPortal-VPC`, operating inside a secure Classless Inter-Domain Routing (CIDR) block of `10.0.0.0/16`.
*   **Security Baseline:** Explicitly disabled default DNS hostname exposure and isolated standard network routes to keep internal node naming anonymous to external network mapping tools.

---

### 2. Multi-AZ Subnet Segmentation Strategy
High availability and strict component segmentation are achieved by mapping public and private networks across discrete geographic boundaries.

![Multi-AZ Subnet Partitioning](./images/SUBNETS.png)

*   **Public DMZ Layer:** Formed `PlacementPortal-Pub-Subnet-AZ-A` and `AZ-B` (`10.0.1.0/24` and `10.0.2.0/24`) to explicitly host public-facing infrastructure components like the Application Load Balancer (ALB).
*   **Private Compute Boundary:** Established `PlacementPortal-Priv-Subnet-AZ-A` and `AZ-B` (`10.0.11.0/24` and `10.0.12.0/24`) to run the Node.js application instances. These private subnets lack public IPv4 address mappings, making them entirely un-routable directly from the public internet.

---

### 3. Edge Perimeter Access: Internet & NAT Gateways
To safely manage traffic, ingress and egress data paths use separate gateway mechanics.

| Component Name | Type | Purpose & Architectural Strategy |
| :--- | :--- | :--- |
| **PlacementPortal-IGW** | Internet Gateway | Attaches directly to the VPC to enable inbound HTTPS traffic to reach the ALB. |
| **PlacementPortal-NAT-GW** | Network Address Translation | Multi-AZ NAT Gateway routing out of the public zone, allowing private EC2 nodes to pull secure npm updates securely without accepting inbound public access links. |

![Internet Gateway Egress Config](./images/Igw.png)
![NAT Gateway Inbound-Outbound Isolation](./images/Nat-Gw.png)

---

### 4. Deterministic Routing Architecture (Route Tables)

Traffic routing matrices ensure that components in different zones use distinct pathways for network visibility.

#### A. Public Routing Configuration
Public subnets map their default target boundary (`0.0.0.0/0`) directly through the Internet Gateway (`igw-070921cb5773fc1f8`), making edge assets responsive to incoming CloudFront reverse-proxy requests.

![Public Ingress Route Table](./images/pub-rt-1.png)
![Public Subnet Target Association](./images/pub-rt-2.png)

#### B. Private Routing Configuration
Private compute layers channel their default route (`0.0.0.0/0`) explicitly through the NAT Gateway (`nat-029204f25f53e7b18`). This guarantees backend nodes can perform out-of-band communication (such as reaching the MongoDB Atlas database engine) while completely shielding internal server ports.

![Private Egress Route Table](./images/priv-rt-1.png)
![Private Subnet Target Association](./images/priv-rt-2.png)

---

### 5. Multi-Layer Firewalls (Stateful Security Groups)

Security Group rules act as distributed hypervisor-level firewalls to enforce the principle of least privilege between the perimeter and the compute cores.

#### A. Edge Layer: Application Load Balancer Security Group (`PlacementPortal-ALB-SG`)
This group manages the public ingress point, acting as the perimeter shield.

![ALB Perimeter Firewall Rules](./images/sg-alb.png)

*   **Inbound Access Rules:** Open strictly to standard web access vectors over **HTTP (Port 80)** and **HTTPS (Port 443)** from anywhere (`0.0.0.0/0`) to accept reverse-proxied user requests arriving via the CloudFront CDN edge.

#### B. Compute Layer: Backend Application Security Group (`PlacementPortal-Backend-SG`)
This group establishes a secure perimeter around the running application code.

![Backend EC2 Compute Firewall Rules](./images/sg-ec2.png)

*   **Zero-Trust Restriction:** Rather than opening port 5000 to the wider internet, the inbound rules strictly restrict access to the specific security group ID of the load balancer (`sg-0922cc165273b6573`). 
*   **Security Enforcement:** This prevents malicious actors from bypassing your network architecture to attack your node application servers directly, ensuring every bit of traffic is inspected and distributed by the load balancing layer first.

--------------------------------------------------------------------------