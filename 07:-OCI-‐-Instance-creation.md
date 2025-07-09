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

CPrimary VNIC Information section.

### **8. Add SSH Keys**
- For Linux instances:
  - Upload your public SSH key or generate a new one in the console.
  - This key is used for secure SSH access to the instance.
- For Windows instances:
  - Set a password or use a key, depending on the image.

### **9. (Optional) Advanced Options**
- Adjust boot volume size.
- Add cloud-init scripts for automation.
- Enable Bastion host access.
- Configure placement options (dedicated host, capacity reservation, preemptible instance, etc.).

### **10. Review and Create**
- Review your configuration.
- Click **Create**. The instance will be provisioned and start booting up.

### **11. Access the Instance**
- Once the instance status is **Running**, note the public IP address.
- For Linux: Use SSH to connect (`ssh opc@`).
- For Windows: Use Remote Desktop Protocol (RDP) with the assigned credentials.

---

## Example: Creating a Linux VM Instance

1. **Name:** `web-server-01`
2. **Compartment:** `pavancyberdude`
3. **Image:** Oracle Linux 8.x
4. **Shape:** `VM.Standard2.1` (1 OCPU, 15 GB RAM)
5. **VCN/Subnet:** `OCI_SCM_VCN` / `public-subnet (10.0.2.0/24)`
6. **SSH Key:** Upload your public key (e.g., `~/.ssh/id_rsa.pub`)
7. **Boot Volume:** Default size (or adjust as needed)
8. **Create**

After a few minutes, your instance will be running and accessible via SSH.

---

## Summary Table: Instance Creation Steps

| Step                   | Action/Selection                       | Example Value                |
|------------------------|----------------------------------------|------------------------------|
| Name                   | Enter instance name                    | `web-server-01`              |
| Compartment            | Select compartment                     | `pavancyberdude`             |
| Image                  | Choose OS image                        | Oracle Linux 8.x             |
| Shape                  | Select compute shape                   | `VM.Standard2.1`             |
| VCN/Subnet             | Choose network                         | `OCI_SCM_VCN/public-subnet`  |
| SSH Key                | Upload/generate SSH key                | `~/.ssh/id_rsa.pub`          |
| Boot Volume            | Set size (optional)                    | 50 GB                        |
| Advanced Options       | Configure as needed                    | cloud-init, placement, etc.  |
| Create                 | Launch the instance                    |                              |

---

After creation, you can manage, connect, and scale your instance as required.

