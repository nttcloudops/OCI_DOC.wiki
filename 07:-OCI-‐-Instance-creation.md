## What is an Instance in OCI?

* An **instance** in Oracle Cloud Infrastructure (OCI) is a compute resource-essentially a virtual machine (VM) or a bare metal server-that we can provision in the cloud to run applications, services, or workloads. 
* Instances can be Linux or Windows machines, and we can choose their compute capacity (CPU, memory, etc.) based on our needs. 
* OCI supports several types of instances:
1.  **Bare Metal:** Dedicated physical servers for maximum performance and isolation.
1.  **Virtual Machine (VM):** Virtualized compute resources running on shared physical hardware.
1.  **Dedicated VM Host:** Multiple VMs running on a dedicated bare metal server.

we can start, stop, restart, or terminate instances as needed. When we terminate an instance, changes to local drives are lost, but data on attached block volumes is retained.

---

## Step-by-Step Approach for Instance Creation in OCI via Interface

Below is a detailed, step-by-step guide to creating a compute instance using the OCI Console, with practical examples.

### **1. Prerequisites**
- You need an OCI account with appropriate permissions.
![image](https://github.com/user-attachments/assets/6752124e-4ff4-4e7c-9f77-c3527586fe62)

- A Virtual Cloud Network (VCN) and subnet must be available (can be created using the VCN Wizard).
![image](https://github.com/user-attachments/assets/31ee5c5b-26ce-4411-9646-d3435283106c)

- SSH key pair (for Linux instances) or password (for Windows instances).

### **2. Navigate to Compute Instances**
- Log in to the OCI Console.
![image](https://github.com/user-attachments/assets/287a2e64-ba0c-4c10-915f-8bbf95efff7f)

- Go to **Menu > Compute > Instances**.
![image](https://github.com/user-attachments/assets/50f29e19-55ab-471b-b153-5f0292e2971d)

### **3. Start Instance Creation**
- Click **Create Instance**.
![image](https://github.com/user-attachments/assets/0a910f25-678c-4ff2-9252-00e8c5cd13e8)

### **4. Configure Basic Details**
- **Name:** Enter a name for your instance (e.g., `web-server-01`). The name does not have to be unique.
- **Compartment:** Select the compartment where the instance will reside.
![image](https://github.com/user-attachments/assets/515ee45b-f547-4cf5-85d8-9561e6090823)

![image](https://github.com/user-attachments/assets/972692b0-b52a-42b6-b55b-ac387a98e0c4)

- **Placement:** Select the AD/FD where the instance will reside.
![image](https://github.com/user-attachments/assets/237b7276-2551-41a7-b87a-e90be5f89932)

### **5. Select an Image**
- **Operating System/Image:** Choose an OS image (e.g., Oracle Linux, Ubuntu, Windows Server). For example, select the latest Oracle Linux image.
![image](https://github.com/user-attachments/assets/37c0911e-e200-444c-b686-d11b377cde2d)

### **6. Choose a Shape**
- Click **Show Shape, Network and Storage Options** (or similar).
- **Shape:** Click **Change Shape** and select the desired compute shape (e.g., `VM.Standard2.1` for a VM with 1 OCPU and 15 GB memory).

![image](https://github.com/user-attachments/assets/7576c478-662e-4117-a342-202a236aa044)
![image](https://github.com/user-attachments/assets/17e14e67-955a-4844-8c62-e8449aec7dd7)

  - For GPU workloads, select a GPU shape.
  - For high-performance needs, select a bare metal shape.

### **7. Configure Networking**
- **VCN/Subnet:** Select the VCN and subnet where the instance will be launched (e.g., `10.0.2.0/24` public subnet).

-- Click **Next** to navigate to the **Networking** for Primary VNIC Information section.
![image](https://github.com/user-attachments/assets/ea2af331-2b21-46e4-8648-0a7f420c5a16)

### **8. Add SSH Keys**
- For Linux instances:
  - Upload your public SSH key or generate a new one in the console, Here we will be selecting option **generate a key pair for me**
    and save private & public key
![image](https://github.com/user-attachments/assets/bc2c6ca4-4396-48d4-b913-8711b68ef1c5)
  - This key is used for secure SSH access to the instance.
  **download Both private and public keys are in PEM format**
  - To log in to the instance, we need to convert them to PPK format using the puttygen application."
  - Load existing private key file
![image](https://github.com/user-attachments/assets/23c309af-62f1-4e57-9ec1-ba87fb8d2dc2)

![image](https://github.com/user-attachments/assets/08f95108-7485-4037-9018-44d025be1baa)

![image](https://github.com/user-attachments/assets/d80f377f-6aea-4d6c-a4f0-7e53546d294d)

- For Windows instances:
  - Set a password or use a key, depending on the image.

### **9. skip boot volume option for now**
### **10. Review and Create**
- Review your configuration.
- Click **Create**. The instance will be provisioned and start booting up.
![image](https://github.com/user-attachments/assets/7a49a0dd-a6c6-44f3-905d-49b6d5923c1e)

### **11. Access the Instance**
- Once the instance status is **Running**, note the public IP address.

![image](https://github.com/user-attachments/assets/fb26ed23-b790-4bc5-b789-081620643bdd)

- For Linux: Use SSH to connect (`ssh opc@`).
- For Windows: Use Remote Desktop Protocol (RDP) with the assigned credentials.


