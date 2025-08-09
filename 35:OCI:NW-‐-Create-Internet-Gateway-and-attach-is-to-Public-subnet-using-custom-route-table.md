# step-by-step process to create an **Internet Gateway** in Oracle Cloud Infrastructure (OCI) 
and attach it to a Public subnet using a custom route table:

## Step-by-Step Process

### 1. Create an Internet Gateway (IGW)

- Navigate to the **Networking** section in the OCI Console.
- Open your **Virtual Cloud Network (VCN)**.
<img width="1052" height="551" alt="image" src="https://github.com/user-attachments/assets/7d607d41-7097-4af5-a2b5-f563871948aa" />

- Under the “Gateways” menu, go to **Internet Gateways**.
- Click **Create Internet Gateway**.
  - Enter a friendly name.
<img width="642" height="318" alt="image" src="https://github.com/user-attachments/assets/c36bc55e-3d94-446f-8403-fd3b5b1544e1" />

  - Choose the appropriate compartment.
<img width="642" height="318" alt="image" src="https://github.com/user-attachments/assets/6c60ea86-5a55-4799-b938-0f31219e6412" />

- Click **Create Internet Gateway**. Your IGW is now attached to this VCN but not yet in use by any subnet.
<img width="1272" height="318" alt="image" src="https://github.com/user-attachments/assets/9a0b092c-08d3-4680-8e75-736901fad5d2" />

### 2. Create/Identify the Route Table

- Still within your VCN, click on **Routing** tab.
- For good practice and better management, create a new **custom route table** for your public subnet, or identify the one you want to use.
  - Click **Create Route Table** or use an existing one.
  - Give it a descriptive name.
<img width="698" height="445" alt="image" src="https://github.com/user-attachments/assets/d9b64e31-70fe-4a98-adf8-cf5c57aa3192" />


### 3. Add a Route Rule to the Route Table

- In the chosen custom route table, click **Add Route Rules**.
<img width="698" height="445" alt="image" src="https://github.com/user-attachments/assets/54e4c5f6-5587-4ae1-9c3b-4f28070adf39" />

- Enter the following for the route rule:
  - **Destination CIDR Block:** `0.0.0.0/0` (routes all outbound traffic to the internet)
  - **Target Type:** Internet Gateway
  - **Target Internet Gateway:** Select the IGW you just created.
<img width="1005" height="427" alt="image" src="https://github.com/user-attachments/assets/c3073f32-dbfc-46df-8237-55e3690e4efd" />

- Click **Add Route Rule** to save it.
<img width="1919" height="427" alt="image" src="https://github.com/user-attachments/assets/993b8cf1-999a-4664-a4e1-84000964f207" />

### 4. Attach Route Table to Public Subnet

- In VCN's menu, click **Subnets**.
<img width="1919" height="427" alt="image" src="https://github.com/user-attachments/assets/38dd0b65-11ed-4570-a443-a5d362b12d72" />

- Click on your **public subnet**.
<img width="1114" height="654" alt="image" src="https://github.com/user-attachments/assets/2078ff84-5f2e-4ed1-af1a-3922283e47fd" />

- Click **Edit**.
<img width="1911" height="654" alt="image" src="https://github.com/user-attachments/assets/f3ea6461-b90f-40b8-b9c0-700dda92ca04" />

- Change/Set the associated route table to your new (or desired) custom route table.
- Save changes.
<img width="1217" height="417" alt="image" src="https://github.com/user-attachments/assets/977d1ff4-8a7c-4fe6-87ab-a5d79c15d65f" />

### 5. Configure Security Rules (if needed)

- Make sure the **security list** or **network security group (NSG)** associated with your public subnet has the necessary **ingress** (e.g., TCP/22 for SSH, HTTP/80, HTTPS/443) and **egress** rules to allow internet access.
- If you use the default security list, review default rules and add custom ones if required.

### Summary Table

| Task                                             | Where to Do It                      | Key Setting or Action                      |
|--------------------------------------------------|-------------------------------------|--------------------------------------------|
| Create Internet Gateway                          | VCN > Internet Gateways             | Name, Compartment, Enable                  |
| Create/Choose Custom Route Table                 | VCN > Route Tables                  | Name, (optional: Description)              |
| Add Route Rule for IGW                           | Selected Route Table                | Dest: 0.0.0.0/0 → Target: IGW              |
| Attach Route Table to Public Subnet              | VCN > Subnets > [Subnet Name]       | Set Route Table to Custom Table            |
| Set Security Rules for Subnet                    | VCN > Security Lists/NSGs           | Ingress/Egress for required ports          |

