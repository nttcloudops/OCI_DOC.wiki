## Step-by-Step Process: OCI Hub Networking Components.

### 1. Create the Hub VCN

1. **Go to the OCI Console** and navigate to the main menu (≡) > Networking > Virtual Cloud Networks.
<img width="538" height="396" alt="image" src="https://github.com/user-attachments/assets/e9284e8c-0110-4301-bd67-1961aa02ba9c" />

2. Click **Create VCN**.
<img width="538" height="396" alt="image" src="https://github.com/user-attachments/assets/52be11c3-5178-4baa-acf3-0b88717be32d" />

3. Enter a **name** for your Hub VCN (e.g., "Hub-VCN").
<img width="538" height="396" alt="image" src="https://github.com/user-attachments/assets/7d581701-18c0-4986-83c0-626b318df2d0" />


4. Specify the **IPv4 CIDR block** for the VCN (e.g., 10.0.0.0/16).
<img width="538" height="396" alt="image" src="https://github.com/user-attachments/assets/1d7bcad3-64db-4e9e-b619-89f37384c7c3" />

5. Choose the **compartment** where the VCN resides.
<img width="538" height="396" alt="image" src="https://github.com/user-attachments/assets/6778e3b9-f134-4eab-a3b9-9c06a30397dc" />

6. Click **Create VCN**. Wait until status shows as “Available”
<img width="1021" height="550" alt="image" src="https://github.com/user-attachments/assets/f84a3386-4e2f-48c7-95d2-3b0a43182c02" />


### 2. Create the Hub Public Subnet

1. Select the newly created **Hub VCN** from the Virtual Cloud Networks list.
2. Go to the **Subnets** tab and click **Create Subnet**.
3. Enter a **name** for your public subnet (e.g., “Hub-Public-Subnet”).
4. Confirm the **compartment**.
5. Choose **Subnet Type**: “Regional” (recommended) ensures the subnet spans all availability domains.
6. Specify the **CIDR Block** for the subnet (e.g., 10.0.1.0/24).
7. Set **Subnet Access** to “Public Subnet”.
8. In **Route Table**, select the appropriate route table (or leave default for now).
9. In **Security Lists**, select the security list you plan to use (you can update later, see step 3).
10. Click **Create Subnet**

### 3. Manually Create and Assign a Security List

**A. Creating the Security List**
1. With your Hub VCN still selected, find the **Security Lists** section.
2. Click **Create Security List**.
3. Enter a **friendly name** (e.g., “Hub-Public-SL”).
4. Choose the correct **compartment**.
5. Add **Ingress Rule(s)**, e.g.:
    - Source CIDR: `0.0.0.0/0`
    - IP Protocol: `TCP`
    - Source Port Range: (leave blank for all)
    - Destination Port Range: `22` (for SSH) or others as required
6. Add **Egress Rule(s)**, e.g.:
    - Destination CIDR: `0.0.0.0/0`
    - IP Protocol: `All Protocols`
7. Click **Create Security List**

**B. Assign Security List to Subnet**
1. Go back to the **Subnets** tab in the VCN.
2. Click the desired subnet (“Hub-Public-Subnet”).
3. Click **Edit** to modify the Security Lists.
4. Add your new custom security list (“Hub-Public-SL”) and remove the default one if you prefer.
5. Save changes.