## A Gateway in Oracle Cloud Infrastructure (OCI) is a crucial network component that acts as an entry and exit point for moving data between OCI Virtual Cloud Network (VCN) and other networks, such as the public internet, Oracle services, on-premises environments, or even other VCNs. 

## Each gateway serves a specific purpose in enabling, securing, and managing connectivity, both internally and externally

**Internet Gateway:** 
1. The only way for resources (instances) with public IPs, within public subnets, to reach the Internet and vice versa. 
1. Only one IGW per VCN is permitted; traffic control is managed via route tables and security lists.

**Service Gateway:** 
1. Gives private network-only access to supported Oracle Cloud services. 
1. Data never leaves the Oracle network — as opposed1 to the Internet Gateway, which route via the internet.

**Dynamic Routing Gateway:**
1. Functions as a virtual router, enabling connections to on-premises networks or to remote VCNs (in same/different regions). 
1. It must be attached to the VCN to route traffic outside it.
<img width="2644" height="2184" alt="image" src="https://github.com/user-attachments/assets/d7c8d1d2-e466-4af7-8e80-68b3e2507f91" />

1. Gateways and route tables are foundational to secure, flexible networking in OCI. 
1. By associating appropriate route rules with your network gateways and subnets, you control the flow of traffic—whether within the cloud, to the internet, or to remote locations.

# Route Tables
Each route table is attached to a subnet or gateway and defines how outbound traffic is routed.

## Each rule in a table has:
1. Destination CIDR block: Range of IPs (e.g., 0.0.0.0/0 for all destinations)
1. Target: The next hop—usually a gateway