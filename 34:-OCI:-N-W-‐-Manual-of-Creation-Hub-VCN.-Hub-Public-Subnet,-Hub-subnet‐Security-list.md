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
<img width="1021" height="550" alt="image" src="https://github.com/user-attachments/assets/0029e81d-4930-4c7f-b9b9-b1a35c964532" />

2. Go to the **Subnets** tab and click **Create Subnet**.
<img width="1021" height="550" alt="image" src="https://github.com/user-attachments/assets/76d9b51e-569d-4345-bcad-fea3267e4083" />

3. Enter a **name** for your public subnet (e.g., “Hub-Public-Subnet”).
4. Confirm the **compartment**.
<img width="1021" height="746" alt="image" src="https://github.com/user-attachments/assets/16915632-74cc-4442-ad07-7cafd95a497a" />

5. Choose **Subnet Type**: “Regional” (recommended) ensures the subnet spans all availability domains.
<img width="1021" height="380" alt="image" src="https://github.com/user-attachments/assets/59b0ad82-0cb4-4319-be72-164cfd9a9abc" />

6. Specify the **CIDR Block** for the subnet (e.g., 10.0.1.0/24).
<img width="1021" height="471" alt="image" src="https://github.com/user-attachments/assets/ddec3326-29f9-4471-8a43-89b87838710d" />

7. Set **Subnet Access** to “Public Subnet”.
<img width="1021" height="744" alt="image" src="https://github.com/user-attachments/assets/aaf3f428-bff5-48df-b2e6-24d8a96e29d4" />

8. In **Route Table**, select the appropriate route table (or leave default for now).
<img width="1021" height="744" alt="image" src="https://github.com/user-attachments/assets/dbf16bce-b557-42e0-8e00-a0a9b23cdc14" />

9. In **Security Lists**, select the security list you plan to use (you can update later, see step 3).
<img width="1021" height="744" alt="image" src="https://github.com/user-attachments/assets/f3f465a7-abe5-4a58-bdd5-a67109c25eee" />

10. Click **Create Subnet**
<img width="1677" height="528" alt="image" src="https://github.com/user-attachments/assets/30b49a75-4075-438e-8529-4f0c217303f6" />

### 3. Manually Create and Assign a Security List

**A. Creating the Security List**
1. With your Hub VCN still selected, find the **Security Lists** section.
<img width="1677" height="528" alt="image" src="https://github.com/user-attachments/assets/3c89a64e-9b53-4ea6-8967-2d02b2bf9b93" />

2. Click **Create Security List**.
<img width="1677" height="528" alt="image" src="https://github.com/user-attachments/assets/8de75153-6277-459b-ab45-ff069e5116ea" />

3. Enter a **friendly name** (e.g., “Hub-Public-SL”).
4. Choose the correct **compartment**.
<img width="1002" height="528" alt="image" src="https://github.com/user-attachments/assets/356ae40e-a513-4536-b2d4-4b6a04a74c71" />

5. Add **Ingress Rule(s)**, e.g.:
    - Source CIDR: `0.0.0.0/0`
    - IP Protocol: `TCP`
    - Source Port Range: (leave blank for all)
    - Destination Port Range: `22` (for SSH) or others as required
<img width="1002" height="740" alt="image" src="https://github.com/user-attachments/assets/4788298c-4a5d-40c1-b3c1-530c7fcf7682" />

<img width="1002" height="740" alt="image" src="https://github.com/user-attachments/assets/8e7c6af2-c9dd-4dd6-b7c7-9fc2f7137e82" />

6. Add **Egress Rule(s)**, e.g.:
    - Destination CIDR: `0.0.0.0/0`
    - IP Protocol: `All Protocols`
<img width="1002" height="740" alt="image" src="https://github.com/user-attachments/assets/94412ffd-19a9-49d8-bf52-68fa826c126f" />


7. Click **Create Security List**
<img width="1002" height="740" alt="image" src="https://github.com/user-attachments/assets/acae00d1-9d45-4df6-b730-527885f23bc9" />

**B. Assign Security List to Subnet**
1. Go back to the **Subnets** tab in the VCN.
<img width="1694" height="488" alt="image" src="https://github.com/user-attachments/assets/afa974cf-a14a-4fed-b3b1-bf803382b203" />

2. Click the desired subnet (“Hub-Public-Subnet”).
<img width="902" height="488" alt="image" src="https://github.com/user-attachments/assets/23cf226f-362f-4e53-9b92-d1182cf765c3" />

3. Click **Edit** to modify the Security Lists.
<img width="1898" height="665" alt="image" src="https://github.com/user-attachments/assets/05b2e4e2-8055-4687-ab06-c00b0bb2ab6b" />


4. Add your new custom security list (“Hub-Public-SL”) and remove the default one if you prefer.
<img width="1701" height="496" alt="image" src="https://github.com/user-attachments/assets/505bb70d-2a9a-435c-831a-503c05f622ab" />
<img width="1691" height="496" alt="image" src="https://github.com/user-attachments/assets/3e05cf14-0149-47fb-8af6-cf0b572f82da" />

5. Save changes.