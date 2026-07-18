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

---

## 🪣 Static Asset Architecture & Secure Object Storage (Amazon S3)

To deliver a high-performance, decoupled frontend interface for the Placement Portal application, the static presentation tier was externalized from the computing nodes and deployed directly to **Amazon Simple Storage Service (S3)**. This architecture ensures maximum availability, global scalability, and zero resource consumption on the core backend server instances.

---

### 1. Object Storage Container & Directory Structure
The application's web binaries, routing elements, layouts, and asset directories are encapsulated inside a globally unique object storage container.

![Amazon S3 Bucket Object Management Matrix](./images/Screenshot%202026-07-18%20224917.png)

*   **Bucket Provisioning Strategy:** Created a production-grade, general-purpose S3 bucket named `placementportal-frontend-static`.
*   **Asset Distribution & Type Mapping:** Uploaded and structured a total of 12 critical application objects using the **Standard Storage Class** to guarantee $99.999999999\%$ data durability. The core application pages are deployed as discrete objects:
    *   `admin.html` (38.2 KB) – Administrative configuration dashboard console.
    *   `applied-jobs.html` (6.3 KB) – Student tracking panel for monitoring real-time recruitment applications.
    *   `dashboard.html` (2.0 KB) – Core workspace hub interface serving post-authentication components.
*   **Nested Dependency Subdirectories:** Structured separate structural storage prefixes (folders) within the bucket namespace, including `css/` and `fixtures/`, ensuring that compiled presentation stylesheets and static data frameworks maintain exact structural parity with local production builds.

---

### 2. Perimeter Access Controls & Origin Shielding (Bucket Policy)
To enforce strict defense-in-depth security principles, the object assets are isolated from the public internet using a rigorous **Origin Access Control (OAC)** access policy grid.

![Amazon S3 Resource IAM Access Control Policy Block](./images/Screenshot%202026-07-18%20224933.png)

*   **Block Public Access Isolation:** The structural **Block Public Access settings are explicitly turned ON** for this bucket. This setting drops all broad anonymous public internet requests, effectively mitigating risks associated with misconfigured object access control lists (ACLs).
*   **Least-Privilege Resource Access Control:** Implemented an enterprise-grade JSON IAM resource policy block (`PolicyForCloudFrontPrivateContent`) that locks down object visibility strictly to the global edge network proxy:
    *   **Trusted Principal Control:** The policy strictly restricts target validation permissions by binding the `Principal` entity explicitly to the internal AWS CloudFront service footprint (`cloudfront.amazonaws.com`).
    *   **Granular Action Scoping:** The security statement isolates permissible commands strictly to `s3:GetObject` workflows, ensuring no external entity can delete, list, or overwrite resources.
    *   **Cryptographic Conditional Binding:** Evaluates incoming request variables using a strict `StringEquals` condition framework. The entry path will automatically drop any request unless it explicitly originates from the designated, authorized corporate distribution ARN footprint:
        `arn:aws:cloudfront::158018604785:distribution/E1N1UC6XAQQU29`

This decoupled architecture guarantees that the application front-end bundles are served at ultra-low latency via the regional edge cache arrays, while keeping the data storage tier entirely walled off from malicious scanning networks.

---

## 🖥️ Compute Provisioning, Secure IAM Governance & Ingress Load Balancing

To scale the dynamic MERN backend service while completely removing direct public internet exposure, a highly available compute plane was engineered. This configuration pairs isolated **Amazon EC2 Instances** with stateful **AWS Identity and Access Management (IAM)** controls and an **Application Load Balancer (ALB)** cluster proxy target framework.

---

### 1. Isolated Private Compute Provisioning (EC2 Core)
The processing runtime runs encapsulated inside isolated virtual environments partitioned across distinct physical availability zones to achieve complete environmental failure isolation.

![EC2 Server Instance Node A Configuration](./images/ec2-2.png)
![EC2 Server Instance Node B Configuration](./images/ec2-1.png)

*   **Instance Classing Strategy:** Provisioned two high-efficiency **t3.micro** compute instances named `PlacementPortal-Backend-Server-AZ-A` (`i-0b0c2a0e56713c442`) and `PlacementPortal-Backend-Server-AZ-B` (`i-0300bb77782e635f8`).
*   **Zero-Trust Subnet Placement:** Evaluated and dropped the nodes explicitly inside the secure private subnet boundaries:
    *   Server A: `PlacementPortal-Priv-Subnet-AZ-A` (`subnet-095b18e8902aab827`) mapping internal IP `10.0.11.209`.
    *   Server B: `PlacementPortal-Priv-Subnet-AZ-B` (`subnet-01800cf7af4705ae6`) mapping internal IP `10.0.12.21`.
*   **Ingress Network Blindness:** Both instances operate without any public IPv4 addresses or public DNS endpoint records assigned. They are fully hidden from direct internet-wide network scanners.

---

### 2. Identity Governance & Systems Manager Access Setup (IAM Role)
To implement a keys-free management standard, programmatic access profiles were engineered to safely link compute assets to structural management layers.

![IAM Role Strategy and Core Management Policies](./images/IAM-Role.png)

*   **Instance Profile Engineering:** Created a dedicated IAM Execution Role named `PlacementPortal-EC2-Logging-Role` to manage secure communications between the instances and internal AWS endpoints.
*   **Policy Bindings:** Enforced strict policy mappings by attaching core managed privilege vectors directly to the profile:
    *   `AmazonSSMManagedInstanceCore`: Grants the core systems execution permissions necessary to establish shell channels without managing SSH keys or provisioning intermediate bastion jump boxes.
    *   `CloudWatchAgentServerPolicy`: Grants the host permission to push system-level infrastructure logs directly up to the global log aggregators.
*   **Compute Profile Attachment:** Linked this profile directly to the running compute servers. The underlying hypervisor pushes rotating temporal credentials directly into the instances, completely avoiding the risk of placing hardcoded security credentials on persistent root storage disks.

---

### 3. Keyless Operational Shell Interactivity (Systems Manager Session Manager)
Because the instances reside entirely inside private subnets without incoming public network exposure, standard SSH access over Port 22 is completely disabled. Remote configuration tasks are handled securely through an encrypted management tunnel.

#### A. Secure Infrastructure Connection Protocol
1. **SSM Agent Handshake:** The background `amazon-ssm-agent` daemon running inside the EC2 operating system reads the attached `PlacementPortal-EC2-Logging-Role` profile.
2. **Reverse Tunnel Initiation:** The agent establishes a secure outbound connection to the regional **AWS Systems Manager (SSM)** service endpoint using the NAT Gateway pathway.
3. **Session Activation:** Instead of opening ports in the security groups, administrators trigger connections from the AWS Console. SSM authenticates the console user's credentials and safely attaches a secure terminal shell straight to the instance via the existing outbound reverse tunnel.

#### B. Post-Connection Configuration Workflows
Once the secure terminal shell session was active on the instances, the environment was configured for production deployment through the following execution lifecycle steps:
1. **OS Optimization & Package Provisioning:** Updated local package managers and pulled core compilation runtimes down through the NAT Gateway:
   ```bash
   sudo apt-get update -y
   sudo apt-get install -y nodejs npm git

Codebase Deployment: Cloned the enterprise repository directly into the compute directory structure and resolved production dependency trees:

Bash
git clone [https://github.com/sattenapallibhanuprakash/PlacementPortal.git](https://github.com/sattenapallibhanuprakash/PlacementPortal.git)
cd AWS-PlacementPortal-main/placement-portal/backend/
npm install --production
Mongoose Context Configuration: Formatted a secure environment configuration mapping local runtime configurations to the remote PlacementPortal-DB MongoDB Atlas connection string.

Daemon Lifecycle Management: Instanced the Express backend runtime using the local PM2 process control configurations array:

Bash
npm install -g pm2
pm2 start ecosystem.config.js
pm2 startup && pm2 save
This setup binds the processes to listen on host internal network loop paths over Port 5000 under an active online self-healing process loop.

4. Hypervisor-Level Security Enforcement (Security Groups)
Distributed firewalls isolate the computing core by restricting resource connectivity paths strictly to the ingress routing infrastructure.

Targeted Port Isolation: The instance firewall controls strictly block access to the backend process port range (Port 5000), rejecting direct external connection strings.

Security Group Reference Rules: The inbound rule matrix sets the Application Load Balancer's specific security profile (sg-0922cc165273b6573) as the only valid source. This ensures that any incoming packet must first be validated, inspected, and distributed by the reverse proxy layer before it can touch the backend process.

5. High-Availability Ingress Traffic Routing (ALB & Target Groups)
The entry plane decouples direct public connections, transforming incoming client sessions into internal balancing steps across the compute cluster targets.

ALB Core Configuration: Provisioned an internet-facing Application Load Balancer named PlacementPortal-Prod-ALB inside the PlacementPortal-VPC framework (vpc-00a4f731e3c6ae031). The asset sits across both public network DMZ zones (subnet-0cf55a437ea9db132 and subnet-0e7415d3f4bede5c2).

Listener Logic: Bound a clear public listener rule monitoring HTTP (Port 80) traffic. It captures public requests redirected from the CloudFront CDN edge and routes them to the backend compute group.

6. Cluster Target Health Group Verification
The proxy routing layer uses automated cluster probing to continuously verify target responsiveness, ensuring that traffic is only sent to functional nodes.

Logical Cluster Aggregation: Created a target group named PlacementPortal-Backend-TG configured to route traffic to instance targets over HTTP Port 5000.

Active Target Mapping: Registered both computing nodes (i-0300bb77782e635f8 and i-0b0c2a0e56713c442) inside the target array.

Health Status Verification: The ALB runs periodic query checks against the designated application endpoint. Both instances show a stable, green Healthy status signature across both availability zones. This confirms that the Node.js application is actively processing operations behind the protective firewall layer.


---------------------------------------------------------------------------

---

## 🚀 End-to-End Application Workflow & Full-Stack Data Verification

To confirm the operational harmony of the entire infrastructure stack, the live system was subjected to a complete transactional lifecycle test. This validation successfully verifies the flow of data from the public-facing user interface down to the persistent cloud database layer.

---

### 1. Canonical Domain Access & Frontend UI Landing
The web portal successfully resolves over public networks, serving optimized interface components handled cleanly by the edge routing architecture.

![Placement Portal Live Landing Interface](./images/Screenshot%202026-07-18%20221202.png)

*   **Production Address Resolution:** Navigating explicitly to `https://placementportal.bhanuprakash.me` proves the authoritative DNS records are properly mapped.
*   **Static Asset Offloading:** The prompt rendering of the clean, modern landing page demonstrates that the underlying content delivery configuration is serving frontend visual bundles seamlessly.
*   **Secure Public Ingress:** The verified HTTPS browser lock signifies proper transport-layer encryption handling before user traffic hits the network core.

---

### 2. User Lifecycle Management: Registration & Authentication
Dynamic database interactions begin at the entry boundaries, validating that new identity records are registered successfully.

![Student Registration Management Interface](./images/Screenshot%202026-07-18%20221339.png)
![Student Core Authentication Gateway](./images/Screenshot%202026-07-18%20221358.png)

*   **Registration Pipeline:** Submitting account registration details for a new student user (`gopi`, `gopi@gmail.com`) triggers an outbound API POST sequence directed through the Application Load Balancer (ALB).
*   **Secure Session Ingress:** The portal's login engine safely handles user authentication requests, establishing stateful sessions and routing the validated user straight into the dynamic workspace panels.

---

### 3. Stateful Workspace Operations: Dashboard & Profile Customization
Once authenticated, the platform establishes stateful context tracking, pulling individualized records from persistent tables and supporting modifications.

![Authenticated Account Landing Dashboard](./images/Screenshot%202026-07-18%20221238.png)
![Dynamic Profile State Presentation](./images/Screenshot%202026-07-18%20221412.png)
![Interactive Profile Customization Studio](./images/Screenshot%202026-07-18%20221423.png)

*   **Dynamic Data Hydration:** The account landing panels pull student-specific data from the storage engine, cleanly greeting the user (`Welcome, gopi`) and displaying relevant job metrics.
*   **Profile Read/Write Mechanics:** The workspace pulls core data onto the `Your Profile` interface. Clicking `Edit Profile` opens an active data configuration form, enabling fields like *Phone*, *Branch*, *CGPA*, and *Skills* arrays to be updated and sent back through the private compute layer.

---

### 4. Database Persistence Verification (MongoDB Atlas Validation)
The ultimate validation step confirms that backend interactions write changes directly into the persistent data structures.

![MongoDB Atlas Document Engine Explorer](./images/Screenshot%202026-07-18%20221612.png)

*   **Verified Connection Status:** The presence of the newly created student object (`_id: ObjectId('6a5bad3f9ad4ebb63676edd1')`) within the live `students` collection of the `placement_prod` database **conclusively proves that the application is successfully connected to the database cluster.**
*   **Decoupled Structural Integrity:** Data fields generated on the frontend map cleanly to the database columns (`name: "gopi"`, `email: "gopi@gmail.com"`).
*   **Cryptographic Salting Compliance:** The `password` string field shows a fully mutated, high-entropy hash (`$2a$10$IjDsvchfZBy...`). This confirms that the Node.js application instances successfully intercepted the password and executed secure encryption algorithms before storing the user record on the remote cloud disks.

-----------------------------------------------------------------------------------------------



### 🔍 System Verification Flow Breakdown

The deployment validation video records the following operational milestones across the infrastructure:

*   **Secure Public Edge Access:** Demonstrates initial client routing using the custom production URL domain (`https://placementportal.bhanuprakash.me`), verifying that the browser successfully establishes an encrypted public transport handshake backed by the custom **AWS Certificate Manager (ACM)** trust chains.
*   **Transactional Ingress Execution:** Captures the student account registration workflow (`bhanuprakash`, `test123456789@gmail.com`). This dynamic request traverses the public network perimeter, routes through the asymmetric layers of the **Application Load Balancer (ALB)**, and safely passes to the Node.js application instances operating inside the isolated private compute subnets.
*   **Dynamic State & Context Management:** Illustrates successful user login, dashboard landing metrics hydration, and authenticated state traversal across the `Your Profile` configuration studio panels.
*   **Persistent Infrastructure Hook Verification:** The walkthrough closes with an explicit verification look inside the backend storage cluster via the **MongoDB Atlas Data Explorer**. Locating the newly registered document object with its corresponding unique `ObjectId` and cryptographically hashed password **conclusively validates successful end-to-end data persistence across the secure VPC architecture.**

-----------------------------------------------------


## 🛠️ Architectural Challenges, Incident Resolutions & Technical Takeaways

Transitioning an enterprise MERN application framework from a volatile local deployment model to a highly available, zero-trust cloud network architecture introduced complex real-world engineering hurdles. Below is the documentation of the architectural challenges faced, the precise configuration faults identified, and the engineering strategies deployed to resolve them.

---

### 1. Isolated Subnet Egress Boundaries & Dependency Resolution
*   **The Challenge:** Deploying the Node.js/Express compute engines into private subnets completely stripped them of public IPv4 addresses to maximize security. However, this broke the application's ability to pull required dependencies (`npm install`) or establish external handshakes with the remote MongoDB Atlas cluster.
*   **The Incident/Error:** Private route tables were initially provisioned without a valid egress gateway target mapping for external traffic paths (`0.0.0.0/0`), resulting in indefinite terminal hanging and connection timeout errors during the initial server provisioning loops.
*   **The Resolution Strategy:** Engineered a high-availability **NAT Gateway** bound directly to the public DMZ subnet layer routing through the Internet Gateway. The private route tables were explicitly reconfigured to direct all `0.0.0.0/0` destination paths through the NAT Gateway instance (`nat-029204f25f53e7b18`), enabling one-way outbound data transmission for packages and database routing while rejecting all unsolicited public ingress traffic.

---

### 2. Multi-Tier Security Profiles & The Principle of Least Privilege
*   **The Challenge:** Establishing communication pipelines across completely decoupled layers (CloudFront $\rightarrow$ ALB $\rightarrow$ EC2 $\rightarrow$ MongoDB Atlas) without introducing wide, insecure ports that expose the internal compute assets to the public web.
*   **The Incident/Error:** To verify initial network reachability, the compute layer firewall profile was temporarily set to an overly permissive state by opening Port 5000 directly to `0.0.0.0/0`, violating corporate zero-trust network baselines.
*   **The Resolution Strategy:** Re-architected a strict, stateful firewall hierarchy leveraging **AWS Security Groups**. The Application Load Balancer group (`PlacementPortal-ALB-SG`) was designated as the sole entry point, accepting public web traffic exclusively over ports 80 and 443. The internal compute layer firewall (`PlacementPortal-Backend-SG`) was tightly locked down, implementing a conditional inbound rule that explicitly blocks all traffic on Port 5000 unless it natively originates from the specific Security Group ID of the ALB (`sg-0922cc165273b6573`).

---

### 3. Remote Infrastructure Management Without Public Shell Vectors
*   **The Challenge:** Configuring directories, environment states, and long-running daemons inside the private subnet compute core without opening standard SSH Port 22 connections to the public internet, which leaves the servers vulnerable to automated dictionary attacks.
*   **The Incident/Error:** Traditional SSH key-pair attachments were unusable due to the complete lack of direct routing paths from public workstations to the private server interfaces, making the nodes initially unreachable for code drops.
*   **The Resolution Strategy:** Deployed **AWS Systems Manager (SSM) Session Manager** to implement a keyless, port-free management runtime. Engineered a dedicated IAM Identity execution profile (`PlacementPortal-EC2-Logging-Role`) with `AmazonSSMManagedInstanceCore` entitlements attached and bound it to the EC2 instances. The background `amazon-ssm-agent` daemon leveraged this role to initiate a stateful, secure outbound reverse tunnel back to the regional AWS management plane, allowing administrators to initiate encrypted terminal sessions natively inside the AWS Console without requiring bastion hosts.

---

### 4. Cross-Platform Boundary Integration & Database Firewalls
*   **The Challenge:** Linking private cloud computing nodes operating behind an AWS perimeter to a remote, fully managed external MongoDB Atlas multi-tenant database cluster.
*   **The Incident/Error:** Initial connection handshakes thrown by the application's Mongoose database driver returned catastrophic validation failures (`MongooseServerSelectionError: connection timed out`), caused by the external cluster dropping un-whitelisted traffic at its own perimeter.
*   **The Resolution Strategy:** Isolated the static public **Elastic IP (EIP)** associated with the AWS NAT Gateway (`34.231.157.98/32`). Navigated to the MongoDB Atlas Network Security manager and provisioned a deterministic IP Access List rule to explicitly whitelist this single gateway signature. This structured network loop allowed the private compute instances to securely forward authentication payloads to the external database via a trusted IP vector while keeping the cluster closed to unauthorized web probes.

---

## 🧠 Core Engineering Takeaways & Core Proficiencies Learned

*   **Production Ingress Management:** Mastered advanced layer-7 edge traffic routing configurations using **Amazon CloudFront Multi-Origin Behavior Polices**. Learned how to split dynamic workloads from static assets at the global edge by applying cache-disabled parameter forwards to targeted URI patterns (`/api/*`).
*   **High-Availability Ingress Architecture:** Developed deep expertise in configuring highly resilient cluster environments across discrete geographical zones (**Multi-AZ Deployment**). Gained hands-on experience registering targeted node arrays and implementing active application health probing on the ALB to automate cluster failovers.
*   **Process Daemon Hardening:** Gained proficiency in headless Linux server administration and service lifecycle management by utilizing **PM2 Process Managers**. Engineered self-healing production running environments configured to auto-restart upon script exceptions and maintain constant application availability under load.
*   **Zero-Trust Security Design:** Cultivated an infrastructure-as-security mindset by structurally isolating cloud network boundaries. Mastered the dependencies regulating CIDR block design, public/private DMZ subnet separation, deterministic route tables, stateful firewalls, and credential-free IAM role token distribution.


