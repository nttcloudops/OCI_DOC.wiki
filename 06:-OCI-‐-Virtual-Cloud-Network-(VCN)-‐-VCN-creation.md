# Virtual Cloud Network (VCN) 
A Virtual Cloud Network (VCN) in Oracle Cloud Infrastructure (OCI) is a customizable private network that provides isolated environments for cloud resources, complete with subnets, gateways, and security controls.

## Step-by-Step VCN Creation 
### 1. **Access the Networking Console**
- Log in to the OCI Console and navigate to **Networking > Virtual Cloud Networks**.
![image](https://github.com/user-attachments/assets/b16c6903-34eb-4251-8ccf-96a8b4125261)
- Click **Start VCN Wizard** and select **VCN with Internet Connectivity**.
![image](https://github.com/user-attachments/assets/c4c455f0-941c-4fd4-9c40-aed35f3ee503)

![image](https://github.com/user-attachments/assets/b7de0cd7-89eb-4812-9845-ea927957f3cd)

### 2. **Configure Basic VCN Settings**
- **Name**: Enter a descriptive name (e.g., `OCI_SCM_VCN`).
- **Compartment**: Select the target compartment (e.g., `SCM`).
- **CIDR Block**: Specify the IPv4 range for the VCN (default: `10.0.0.0/16`). Example: `10.0.0.0/16`.
- **Public Subnet CIDR**: Define a public subnet range (default: `10.0.0.0/24`). Example: `10.0.2.0/24`.
- **Private Subnet CIDR**: Define a private subnet range (default: `10.0.1.0/24`). Example: `10.0.1.0/24`.
![image](https://github.com/user-attachments/assets/b63671cb-2a67-4dc1-80ef-a0dc63dd3f42)

### 3. **Enable Optional Features**
- Check **Use DNS Hostnames** to assign DNS labels (e.g., `OCISCMVCN.oraclevcn.com`).
- Keep default security list rules for SSH access.
![image](https://github.com/user-attachments/assets/7b954b65-51b5-4d3f-bff9-62a8ea93d850)

### 4. **Review and Create**
- Validate the configuration details (e.g., gateways, subnets, route tables).
- Click **Create** to provision the VCN and associated resources.
![image](https://github.com/user-attachments/assets/d61be582-8856-487d-bf07-01ca1ec94a7f)

### 5. **Click on view VCN**
![image](https://github.com/user-attachments/assets/5d00e680-c689-4624-842f-24c37e248d0f)

This configuration creates
- A public subnet with a route to the internet gateway.
- A private subnet with routes to the NAT and service gateways.

---

## Benefits of Using the Wizard
- **Simplified Setup**: Preconfigured gateways, subnets, and security lists reduce manual work.
- **Beginner-Friendly**: Guided workflow minimizes configuration errors.
- **Time Efficiency**: Full network setup completes in minutes.