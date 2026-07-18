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

---

## ⚡ Global Content Delivery Network & Cryptographic Edge Layer

To minimize transmission latency, enforce full end-to-end SSL/TLS data encryption, and optimize compute layer efficiency, a global edge delivery network was integrated using **Amazon CloudFront**, **AWS Certificate Manager (ACM)**, and **AWS Route 53**. 

This deployment establishes high-performance edge caching while splitting static client routing from dynamic compute traffic.

---

### 1. Cryptographic Identity & Public Trust Verification (ACM)
Before exposing the public perimeter, secure communication channels were established using managed public certificates.

![AWS Certificate Manager Configuration](./images/certificates.png)

*   **SSL/TLS Provisioning:** Requested and validated an public **AWS Certificate Manager (ACM)** certificate for `bhanuprakash.me` within the `us-east-1` global endpoint zone.
*   **Cryptographic Transport:** The configuration enables **TLS v1.2/v1.3** communication patterns, shielding user registration packets from man-in-the-middle sniffing vectors between the client's browser and the edge locations.

---

### 2. Edge Content Delivery Network Engine (CloudFront General Settings)
The distribution layer decouples public connection handling from the infrastructure core, routing requests through AWS edge locations.

![CloudFront General Distribution Engine](./images/cloudfront-1.png)

*   **Alternate Domain Configuration (CNAMEs):** Attached the production domain aliases `bhanuprakash.me` and `placementportal.bhanuprakash.me` to the autogenerated distribution domain `d1l01txk89zac6.cloudfront.net`.
*   **Edge Security Hardening:** Enforced the cryptographically secure `TLSv1.2_2021` policy as the minimal perimeter negotiation baseline and mapped `index.html` as the default root object to automate single-page application entry.

---

### 3. Structural Routing Declarations (CloudFront Origins)
To route requests appropriately, the distribution defines clear pathways to separate web-facing components.

![CloudFront Multi-Origin Declarations](./images/cloudfront-2.png)

*   **Static Asset Origin:** Configured an explicit storage origin target mapping directly to the dedicated decoupled **Amazon S3 Storage Bucket** (`placementportal-fronten...`). Access is strictly bounded using an **Origin Access Control (OAC)** policy signature (`E3U58USSSWLYG8`) to prevent public users from bypassing the CDN to access the storage bucket directly.
*   **Dynamic API Compute Origin:** Created a secondary reverse-proxy origin target (`PlacementPortal-ALB-Or...`) pointing directly to the public-facing **Application Load Balancer (ALB)**, bridging the public CDN boundary with the private EC2 subnet nodes.

---

### 4. Edge Behavioral Routing Splitting (CloudFront Behaviors)
Traffic paths are explicitly partitioned at the edge location based on the inbound URI pattern.

![CloudFront Route Separation Rules](./images/cloudfront-3.png)

*   **Path Pattern `/api/*` (Precedence 0):** Intercepts all database and runtime processing triggers, forwarding them directly to the Application Load Balancer proxy cluster. 
    *   **Configuration:** Implemented a zero-cache policy (`Managed-CachingDisabled`) and an all-viewer forward request policy (`Managed-AllViewerExceptHostHeader`) to ensure authorization headers and dynamic payloads pass unhindered to the backend Express processes.
*   **Path Pattern `Default (*)` (Precedence 1):** Routes standard web asset lookups directly to the static S3 storage bucket, optimizing load speeds through optimized browser caching rules (`Managed-CachingOptimized`).

---

### 5. Automated Edge Invalidation Pipelines
To allow rapid software changes to populate globally without cache interference, active edge purge boundaries were integrated.

![CloudFront Invalidation Logs](./images/cloudfront-4.png)

*   **Cache Clear Controls:** Created explicit edge invalidation paths (`/*`) to flush stale, cached compiled assets instantly across every global edge node.
*   **Pipeline Verification:** Verified consistent completion of sequential asset deployments, ensuring update streams update client browsers instantly without requiring structural service reboots.

---

### 6. High-Availability Global DNS Management (Route 53)
Public domain pointers map user connections directly to the cryptographic CDN endpoint.

![Route 53 Hosted Zone Framework](./images/Hosted-Zone.png)
![Route 53 Structural Record Sets](./images/Records.png)

*   **Hosted Zone Resolution:** Activated a public Hosted Zone for the domain `bhanuprakash.me`, managing global zone authoritative name servers directly through the Route 53 platform.
*   **Canonical Alias Anchoring:** 
    *   Provisioned an **A / AAAA Record** alias for both the apex domain `bhanuprakash.me` and the project subdomain `placementportal.bhanuprakash.me`.
    *   Mapped these targets directly to the CloudFront distribution domain (`d1l01txk89zac6.cloudfront.net`), ensuring internet client connections drop into the optimized CDN architecture.


--------------------------------------------------------------------

---

## 🍃 Production Data Persistence & Non-Relational Database Engine

To securely manage transaction states, user profiles, and operational metrics outside of volatile compute nodes, a fully managed cloud database layer was integrated utilizing the **MongoDB Atlas** platform deployed on top of **Amazon Web Services (AWS)** core infrastructure. 

This guarantees dynamic document schema validation, cryptographic isolation, and low-latency database connection pooling.

---

### 1. Multi-Tenant Cloud Provisioning & Regional Mapping
The enterprise persistence engine is engineered as a dedicated data cluster configured on the AWS backbone to maintain high-availability sync arrays with the application servers.

![MongoDB Atlas Production Cluster Initialization](./images/mongodb-1.png)

*   **Managed Cloud Choice (AWS):** Selected **Amazon Web Services (AWS)** as the underlying cloud infrastructure host provider within MongoDB Atlas. This choice ensures low-latency execution paths by placing the data engines on the same global high-performance physical backbone running the application servers.
*   **Regional Placement Alignment:** The cluster is deployed explicitly inside the **us-east-1 (N. Virginia)** region to sit right alongside the application's multi-AZ public and private subnet compute targets. This layout eliminates cross-regional traffic transfer fees and avoids heavy packet transport times.
*   **Database Clustering Config:** Provisioned a cloud cluster named `PlacementPortal-DB` hosting a production database instance named `placement_prod` to manage isolated enterprise operation records.

---

### 2. Collection Topology & Mongoose Schema Mapping
Application record footprints are decoupled cleanly into non-relational document trees, enabling flexible object modeling and swift structural adjustments.

![MongoDB Data Explorer Collections Management](./images/mongodb-2.png)

*   **Enterprise Document Collections:** The system orchestrates dedicated document trees explicitly mapped to store crucial placement logic structures, including:
    *   `admins`: Privileged workspace operations and credential tracking records.
    *   `applications`: Dynamic recruitment pipeline tracking status documents.
    *   `companies`: Corporate profiles, job requirements, and interview eligibility constraints.
    *   `jobs`: Active career listings, criteria parameters, and core payload descriptions.
    *   `students`: Holistic user profiles detailing academic standing, verified contact data, and dynamic skill arrays.
*   **Data Structure Mutation:** Real-time collection documents show successful JSON document initialization, keeping fields like `name`, `email`, and placeholder data structures fully readable by the Mongoose connection adapter.

---

### 3. Strict Network Access Control & Identity Governance

To secure the database boundaries from brute-force password scanning and unauthorized data modifications, access rules are rigidly enforced across three distinct layers.

#### A. Identity & Access Management (IAM) Identity Controls
Authentication to the persistent data layers is strictly gated using centralized role-based access profiles to enforce the principle of least privilege.

![MongoDB Atlas Database Authentication Management](./images/mongodb-3.png)

*   **Administrative Access Provisioning:** Configured a high-privileged database operator account named `bhanu_admin`.
*   **Authentication Standard:** Enforced **SCRAM (Salted Challenge Response Authentication Mechanism)** as the protocol layer, managing cryptographic handshakes between the backend server application and the cluster endpoints.
*   **Privilege Boundary Scope:** Assigned the comprehensive `atlasAdmin@admin` role configuration, granting scope authorities over **All Resources** within the `PlacementPortal-DB` boundary to facilitate database provisioning, custom indexing, and backend connections.

#### B. Perimeter IP Access Whitelisting (Network Security)
Rather than leaving the database ports open to automated internet crawling, access is managed using strict IP filtering principles within the MongoDB Atlas Network Security console.

![MongoDB Atlas Firewall IP Access Whitelisting](./images/mongodb-4.png)

*   **Static NAT Gateway Binding:** The firewall rules explicitly whitelist the specific **Elastic IP (EIP)** signature `34.231.157.98/32` labeled as `nat_gw`. This matches the egress address of the `PlacementPortal-NAT-GW` asset located inside the public subnets.
*   **Compute-to-Database Isolation:** Because the running private compute instances channel their outbound traffic exclusively through the NAT Gateway, MongoDB Atlas recognizes this trusted signature and permits data transfers while rejecting any rogue inbound IP packets trying to reach the data layer.
*   **Secure Development Access:** Kept a secondary active loop entry `106.200.28.104/32` provisioned during the automated deployment cycle, ensuring local environment workflows can test database queries without weakening perimeter access control templates.

#### C. Cryptographic Transport & Cryptographic Salt Mutation
*   **TLS Data Protection:** Connection handles utilize high-entropy URI parameter rules running exclusively over stateful **Transport Layer Security (TLS)** tunnels to encrypt database commands in transit.
*   **Zero-Knowledge Credential Security:** Passwords undergo a security transformation using standard work-factor algorithms before hitting persistent cloud disks. As shown in the active collection screens, entries are mutated into high-entropy cryptographic hashes, ensuring that compromised database files do not leak plaintext authorization profiles.

--------------------------------------------------------------------------