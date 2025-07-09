# Virtual Cloud Network (VCN) 
A Virtual Cloud Network (VCN) in Oracle Cloud Infrastructure (OCI) is a customizable private network that provides isolated environments for cloud resources, complete with subnets, gateways, and security controls.

## Step-by-Step VCN Creation 
### 1. **Access the Networking Console**
- Log in to the OCI Console and then navigate to **Networking > Virtual Cloud Networks**.
![image](https://github.com/user-attachments/assets/84966fc0-bf01-458c-8d69-28127baa9286)

- Click **Start VCN Wizard** and select **VCN with Internet Connectivity**. Click **Start VCN Wizard** button on the bottom right.
![image](https://github.com/user-attachments/assets/196baebf-7634-48ad-9f6f-7e7d1f8e91c6)

### 2. **Configure Basic VCN Settings**
- **Name**: Enter a descriptive name (e.g., `Sandbox`).
- **Compartment**: Select the target compartment (e.g., `Network`).
![image](https://github.com/user-attachments/assets/84364555-f1bf-424a-80f3-ccfb3653c6cb)

- **CIDR Block**: Specify the IPv4 range for the VCN (default: `192.0.0.0/16`). Example: `192.0.0.0/16`.
- **Public Subnet CIDR**: Define a public subnet range (default: `192.0.0.0/24`). Example: `192.0.2.0/24`.
- **Private Subnet CIDR**: Define a private subnet range (default: `192.0.1.0/24`). Example: `192.0.1.0/24`.
![image](https://github.com/user-attachments/assets/09406475-c3d8-48f9-b94f-11e51b8d919c)

click **Next**

### 3. **Review and Create**
- Validate the configuration details (e.g., gatewsubnets, andnets, route tables).
![image](https://github.com/user-attachments/assets/9acd1ea7-7768-4f51-9c3b-7dbebb3a2d53)

![image](https://github.com/user-attachments/assets/2e189793-92af-4f39-a69a-3a7094b5c8d8)

- Click **Create** to provision the VCN and associated resources.

![image](https://github.com/user-attachments/assets/8ef8ea9a-0b8d-4ca1-bc5c-93d13478e67b)

### 4. **Click on view VCN**
![image](https://github.com/user-attachments/assets/c9e96172-9769-437c-8ef0-cc15eeeeae35)

This configuration creates
- A public subnet with a route to the internet gateway.
- A private subnet with routes to the NAT and service gateways.
![image](https://github.com/user-attachments/assets/463d162d-c252-449a-9491-e3c755039c71)

![image](https://github.com/user-attachments/assets/fb2cb844-9e2c-4c8d-b919-2bc74e1d961d)

---

## Benefits of Using the Wizard
- **Simplified Setup**: Preconfigured gateways, subnets, and security lists reduce manual work.
- **Beginner-Friendly**: Guided workflow minimizes configuration errors.
- **Time Efficiency**: Full network setup completes in minutes.