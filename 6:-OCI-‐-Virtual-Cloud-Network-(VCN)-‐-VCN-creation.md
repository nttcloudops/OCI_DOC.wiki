# Virtual Cloud Network (VCN) 
A Virtual Cloud Network (VCN) in Oracle Cloud Infrastructure (OCI) is a customizable private network that provides isolated environments for cloud resources, complete with subnets, gateways, and security controls.

## Step-by-Step VCN Creation 
### 1. **Access the Networking Console**
- Log in to the OCI Console and navigate to **Networking > Virtual Cloud Networks**.
![image](https://github.com/user-attachments/assets/b16c6903-34eb-4251-8ccf-96a8b4125261)
- Click **Start VCN Wizard** and select **Create VCN**.
![image](https://github.com/user-attachments/assets/a192d98d-938f-4c5b-985b-44e2a2014a26)


### 2. **Configure Basic VCN Settings**
- **Name**: Enter a descriptive name (e.g., `OCI_SCM_VCN`).
- **Compartment**: Select the target compartment (e.g., `pavancyberdude`).
- **CIDR Block**: Specify the IPv4 range for the VCN (default: `10.0.0.0/16`). Example: `10.0.0.0/16`.
- **Public Subnet CIDR**: Define a public subnet range (default: `10.0.0.0/24`). Example: `10.0.2.0/24`.
- **Private Subnet CIDR**: Define a private subnet range (default: `10.0.1.0/24`). Example: `10.0.1.0/24`.

### 3. **Enable Optional Features**
- Check **Use DNS Hostnames** to assign DNS labels (e.g., `OCISCMVCN.oraclevcn.com`).
- Keep default security list rules for SSH access.
![image](https://github.com/user-attachments/assets/d65dbc0c-8bd5-49d9-92b0-84bf3b586fae)

### 4. **Review and Create**
- Validate the configuration details (e.g., gateways, subnets, route tables).
- Click **Create** to provision the VCN and associated resources.
![image](https://github.com/user-attachments/assets/e29aa4cf-f7f4-43a3-99c5-73779f3a1027)

---
## Key Components Created by the Wizard
| Component            | Purpose                                                                | Example CIDR/Name                     |
|----------------------|------------------------------------------------------------------------|---------------------------------------|
| **Internet Gateway** | Enables public internet access for resources in the public subnet.     | Auto-generated (e.g., `IG-OCI_SCM`).  |
| **NAT Gateway**      | Allows private subnet resources to initiate outbound internet traffic. | Auto-generated (e.g., `NAT-OCI_SCM`). |
| **Service Gateway**  | Provides access to OCI services (e.g., Object Storage) privately.      | Auto-generated (e.g., `SG-OCI_SCM`).  |
| **Public Subnet**    | Hosts resources requiring public access (e.g., web servers).           | `10.0.2.0/24`.                        |
| **Private Subnet**   | Hosts internal resources (e.g., databases).                            | `10.0.1.0/24`.                        |

---

## Example Configuration
Here’s a sample setup for a VCN named `OCI_SCM_VCN`:
```plaintext
VCN Name: OCI_SCM_VCN  
Compartment: pavancyberdude  
VCN CIDR: 10.0.0.0/16  
Public Subnet: 10.0.2.0/24  
Private Subnet: 10.0.1.0/24  
DNS Hostname: Enabled (OCISCMVCN.oraclevcn.com)
```
This configuration creates
- A public subnet with a route to the internet gateway.
- A private subnet with routes to the NAT and service gateways.

---

## Benefits of Using the Wizard
- **Simplified Setup**: Preconfigured gateways, subnets, and security lists reduce manual work.
- **Beginner-Friendly**: Guided workflow minimizes configuration errors.
- **Time Efficiency**: Full network setup completes in minutes.