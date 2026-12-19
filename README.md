# Azure-VNET-Secure-VMs
Azure Virtual Network Segmentation &amp; Secure Multi-Subnet 


Azure Virtual Network Segmentation & Secure Virtual Machines

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/c3d84fdf-e0d6-4bc3-b221-3059aa1e829f" />

Project Overview

This project demonstrates designing, deploying, and securing a multi-tier virtual network in Microsoft Azure (South Africa North). It covers virtual network segmentation, subnet-level Network Security Groups (NSGs), Linux web server deployment with Nginx, Windows management jump-box configuration, cross-subnet private connectivity testing, and real-world NSG troubleshooting.



Show Code
Download diagram SVG

Infrastructure Inventory


Component	Resource Name	Configuration / Address Space
Resource Group
	Tharong-RG-Production	Region: South Africa North
Virtual Network
	tharong-VNET-Production1	Address Space: 10.0.0.0/16
Web Subnet
	Subnet-Web	CIDR: 10.0.1.0/24 (Associated with Tharong-NSG-Web)
Management Subnet
	Subnet-Management	CIDR: 10.0.2.0/24
Web Tier NSG
	Tharong-NSG-Web	Attached at subnet level to enforce inbound rules uniformly
Management Tier NSG
	Tharong-NSG-Mgmt	Restricts RDP access (3389/TCP) to the administrator's public IP
Web Server VM
	Tharong-VM	Ubuntu Server 24.04 LTS (Standard_DS1_v2), Private IP 10.0.1.4, Public IP 102.37.216.74
Management VM
	Tharong-Mgmt-VM	Windows Server 2022 Datacenter (Standard_DS2_v2), Private IP 10.0.2.4

Infrastructure InventoryExport to Sheets

Network Security Group Rules (Tharong-NSG-Web)

Tharong-NSG-Web is associated directly with Subnet-Web (10.0.1.0/24) so that security policies apply uniformly at the subnet boundary rather than duplicating rules on individual NICs.

Priority	Rule Name	Source	Destination	Destination Port	Protocol	Action	Purpose
100
	Allow-HTTP	Any	Any	80	TCP	Allow	Permits public HTTP web traffic to Nginx
110
	Allow-HTTPS	Any	Any	443	TCP	Allow	Permits encrypted HTTPS web traffic
120
	Allow-SSH-MyIP	My IP Address	Any	22	TCP	Allow	Restricts administrative SSH access strictly to the administrator's public IP
65000
	AllowVnetInBound (Default)	VirtualNetwork	VirtualNetwork	Any	Any	Allow	Allows internal cross-subnet communication (Subnet-Management → Subnet-Web)
65500
	DenyAllInBound (Default)	Any	Any	Any	Any	Deny	Implicit deny-all baseline for unmatched inbound traffic

Network Security Group Rules (Tharong-NSG-Web)Export to Sheets

Implementation & Verification Steps


1. Network Segmentation & NSG Association

• Created Tharong-RG-Production and tharong-VNET-Production1 (10.0.0.0/16), removing the unused default subnet so only Subnet-Web (10.0.1.0/24) and Subnet-Management (10.0.2.0/24) exist.
• Created Tharong-NSG-Web, defined inbound rules (100, 110, 120), and associated the NSG with Subnet-Web.

2. Web Server Deployment & Nginx Setup

• Deployed Tharong-VM into Subnet-Web using Standard_DS1_v2 (selected to align with standardDSv2Family vCPU quota limits in South Africa North).
• Connected via SSH using key-based authentication (chmod 400 Tharong-VM_key.pem) and configured Nginx:bash
sudo apt update && sudo apt install -y nginx
sudo systemctl enable --now nginx
echo "<h1>TharongLabs Production Web Server - Subnet-Web (10.0.1.4)</h1>" | sudo tee /var/www/html/index.html
Use code with caution.

3. Cross-Subnet Connectivity Testing

• Deployed Tharong-Mgmt-VM (Windows Server 2022 Datacenter) into Subnet-Management (10.0.2.0/24) and connected via RDP.
• Verified private communication from Subnet-Management to Tharong-VM (10.0.1.4) over port 80 without traversing the public internet:powershell
Test-NetConnection -ComputerName 10.0.1.4 -Port 80
(Invoke-WebRequest -Uri http://10.0.1.4 -UseBasicParsing).Content
Use code with caution.
• Result: TcpTestSucceeded : True — Azure's default VNet system routes and AllowVnetInBound rule allow seamless intra-VNet routing between 10.0.2.0/24 and 10.0.1.0/24.

Troubleshooting Log & Root Cause Analysis


Issue 1: Browser Timeout (ERR_CONNECTION_TIMED_OUT) Due to Wrong Inbound NSG Port

• Symptom: After installing and starting Nginx on Tharong-VM (102.37.216.74), browsing to http://102.37.216.74 timed out (ERR_CONNECTION_TIMED_OUT) and failed to load the web page.
• Investigation:
	1. Confirmed Nginx was active and listening locally on port 80 inside Tharong-VM.
	2. Verified Tharong-NSG-Web was properly associated with Subnet-Web (10.0.1.0/24).
	3. Audited the inbound security rules on Tharong-NSG-Web and identified two misconfigurations:
		• Rule 100 (Allow-HTTP) was configured with Destination Port 8080 and Protocol Any instead of Port 80 / TCP.
		• Rule 120 (Allow-SSH-MyIP) had Source set to Any, leaving SSH port 22 exposed instead of restricted to the administrator's IP.
• Root Cause: Because Nginx listens on standard HTTP port 80 while the inbound NSG rule only permitted port 8080, inbound HTTP requests hit Azure's default DenyAllInBound (Priority 65500) rule and were dropped at the subnet boundary before reaching the VM.
• Resolution:
	1. Edited Allow-HTTP (Priority 100) to Destination Port 80 and Protocol TCP.
	2. Restricted Allow-SSH-MyIP (Priority 120) from Any to My IP Address to enforce least-privilege administrative access.
	3. Refreshed http://102.37.216.74 in the browser—the custom Nginx banner loaded immediately.

Issue 2: Deliberate Break & Fix Simulation (Port 80 Block)

• Test Action: Added a temporary inbound rule (Deny-HTTP-Test) on Tharong-NSG-Web with Priority 90, Port 80, Protocol TCP, and Action Deny.
• Observation: Refreshing http://102.37.216.74 immediately failed with ERR_CONNECTION_TIMED_OUT.
• Root Cause Analysis: Inspected Effective Security Rules on Tharong-VM's network interface (tharong-vm950) and confirmed that Azure processes NSG rules in ascending numerical order by priority and stops at the first match—causing Priority 90 (Deny) to override Priority 100 (Allow-HTTP).
• Resolution: Deleted Deny-HTTP-Test (Priority 90), restoring normal HTTP traffic flow to Tharong-VM.

Screenshots Evidence


Evidence	File	Description
Architecture Diagram
	screenshots/architecture-diagram.png	Full network topology showing VNet, subnets, NSGs, VMs, and traffic flows
VNet & Subnets
	screenshots/01-vnet-subnets.png	tharong-VNET-Production1 (10.0.0.0/16) with Subnet-Web and Subnet-Management
NSG Inbound Rules
	screenshots/02-nsg-rules.png	Tharong-NSG-Web rules (Allow-HTTP on 80, Allow-HTTPS on 443, Allow-SSH-MyIP on 22)
Live Web Server
	screenshots/03-nginx-live.png	Browser verification at http://102.37.216.74 displaying custom Nginx page
Cross-Subnet Test
	screenshots/04-cross-subnet-test.png	RDP PowerShell output (Test-NetConnection -ComputerName 10.0.1.4 -Port 80)
Break & Fix Rules
	screenshots/05-break-fix-effective-rules.png	Effective security rules showing Priority 90 Deny overriding Priority 100 Allow

Screenshots EvidenceExport to Sheets

Key Architectural Takeaways

• NSG Evaluation Order: Lower priority numbers are evaluated first (100 before 65500), and processing stops on the first matching rule.
• Subnet vs. NIC NSGs: Attaching NSGs at the subnet level simplifies management and prevents conflicting dual-layer filtering between subnet and NIC security rules.
• Public vs. Private IP Routing: External clients reach the web tier via its Public IP (102.37.216.74), while internal management servers communicate securely over private RFC1918 addresses (10.0.2.x → 10.0.1.4) using Azure's built-in VNet routing.
• VNet Peering Readiness: Connecting tharong-VNET-Production1 (10.0.0.0/16) to another VNet (such as a centralized Hub VNet) requires VNet Peering with non-overlapping CIDR ranges.

Cost Management & Cleanup

To prevent ongoing compute charges after verification, both virtual machines were deallocated via Azure CLI:
bash
az vm deallocate --resource-group Tharong-RG-Production --name Tharong-VM --no-wait
az vm deallocate --resource-group Tharong-RG-Production --name Tharong-Mgmt-VM --no-wait
Use code with caution.
