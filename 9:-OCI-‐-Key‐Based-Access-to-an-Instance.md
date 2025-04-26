## Step-by-Step Approach for Key-Based Access to an OCI Instance

Key-based access is the recommended and secure way to connect to Linux instances in Oracle Cloud Infrastructure (OCI). Below is a detailed, step-by-step guide to setting up and using SSH key-based access.

---

### **1. Generate or Obtain an SSH Key Pair**

- **When creating your OCI instance**, you can either:
  - **Upload your own public key** (recommended if you already have a key pair).
  - **Let OCI generate a key pair for you** (you download and securely store the private key).

---

### **2. Locate Your Private Key File**

- The private key file is typically located in your home directory under `.ssh` (e.g., `~/.ssh/id_rsa` on Linux/Mac, or a `.key` file you downloaded from OCI).
- Make sure you have access to this file on the machine you will use to connect to the instance.

---

### **3. Set Proper Permissions on the Private Key File**

- The private key file must be readable only by your user account for SSH to work securely.
- On Linux/Mac, run:
  ```bash
  chmod 400 
  ```
- On Windows:
  - Right-click the private key file, select **Properties**.
  - Go to the **Security** tab, click **Advanced**.
  - Disable inheritance and remove all users except your own.
  - Ensure your user account has **Full control**.

---

### **4. Retrieve the Instance’s Public IP Address**

- In the OCI Console, navigate to your instance’s details page.
- Copy the **Public IP Address** listed for your instance.

---

### **5. Connect to the Instance Using SSH**

- Use the following command format:
  ```bash
  ssh -i  @
  ```
  - ``: Path to your private key (e.g., `~/.ssh/id_rsa` or `ssh-key-2023-02-15.key`)
  - ``: Default username for the OS image (e.g., `opc` for Oracle Linux, `ubuntu` for Ubuntu)
  - ``: The public IP of your instance

- **Example Command**:
  ```bash
  ssh -i ~/.ssh/my_oci_key opc@130.61.104.104
  ```
- The first time you connect, you’ll be prompted to accept the SSH fingerprint. Type `yes` and press Enter.

---

### **6. End Your Session**

- When finished, type `exit` in the SSH session to disconnect.

---

## **Summary Table: Key-Based Access Steps**

| Step                            | Action/Details                                              | Example/Command                                    |
|----------------------------------|------------------------------------------------------------|----------------------------------------------------|
| Generate/Obtain SSH Key Pair     | Use existing or OCI-generated keys                         | `ssh-keygen` or download from OCI                  |
| Set Private Key Permissions      | Restrict access to your user only                          | `chmod 400 ~/.ssh/my_oci_key`                      |
| Retrieve Instance Public IP      | Get from OCI Console                                       | `130.61.104.104`                                   |
| Connect via SSH                  | Use SSH with private key, username, and public IP          | `ssh -i ~/.ssh/my_oci_key opc@130.61.104.104`      |
| Accept SSH Fingerprint           | On first connection, type `yes` when prompted              |                                                    |
| End Session                      | Exit SSH session                                           | `exit`                                             |

---

### **Notes**
- If you lose your private key, you cannot connect via SSH and must create a new instance or use the serial console for recovery.
- For Windows, you can use PowerShell or a tool like PuTTY (with PuTTY, convert the private key to `.ppk` format).
- Always keep your private key secure and never share it.