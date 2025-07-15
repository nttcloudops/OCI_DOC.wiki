## Terraform Notes: Step-by-Step Guide for Terraform Basics: Understanding Infrastructure as Code"

### 1. What Is Infrastructure as Code (IaC)?

- **IaC** is the practice of managing and provisioning computing infrastructure through machine-readable configuration files, not manual processes.
- **Benefits:**
  - Consistency and repeatability
  - Version control
  - Automation
  - Scalability[1]

### 2. Introduction to Terraform

- **Terraform** is a leading IaC tool developed by HashiCorp.
- Uses **HashiCorp Configuration Language (HCL)** to define infrastructure.
- Supports multiple cloud providers (e.g., OCI, AWS, Azure, GCP).

### 3. Key Concepts in Terraform

| Concept         | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| Provider        | Plugin that enables Terraform to interact with a cloud platform (e.g., OCI) |
| Resource        | The basic building block (e.g., compute instance, VCN, subnet)              |
| Module          | Reusable containers for Terraform configurations                            |
| State           | Terraform tracks infrastructure state in state files                        |
| Execution Plan  | Preview of changes Terraform will make before applying them                 |

### 4. Benefits of Using Terraform

- **Consistency:** Infrastructure definitions are code, ensuring uniformity.
- **Scalability:** Easily scale resources up or down.
- **Version Control:** Track changes using Git or similar tools.
- **Automation:** Reduce manual errors and speed up deployments.
- **Multi-Cloud Support:** Manage different clouds with the same tool[1].

### 5. Step-by-Step: Creating Infrastructure with Terraform

#### Step 1: Provider Configuration

- Define the provider and credentials in `provider.tf`:
  ```hcl
  provider "oci" {
    tenancy_ocid     = "ocid1.tenancy.oc1..xxxxxx"
    user_ocid        = "ocid1.user.oc1..xxxxxx"
    fingerprint      = "12:34:56:78:90:AB:CD:EF:..."
    private_key_path = "/path/to/private_key.pem"
    region           = "us-ashburn-1"
  }
  ```

#### Step 2: Define Network Resources

- Create a VCN and subnet in `network.tf`:
  ```hcl
  resource "oci_core_vcn" "example_vcn" {
    cidr_block     = "10.0.0.0/16"
    display_name   = "ExampleVCN"
    compartment_id = var.compartment_id
  }

  resource "oci_core_subnet" "example_subnet" {
    cidr_block     = "10.0.1.0/24"
    vcn_id         = oci_core_vcn.example_vcn.id
    display_name   = "ExampleSubnet"
    compartment_id = var.compartment_id
  }
  ```

#### Step 3: Define Compute Resource

- Create a compute instance in `compute.tf`:
  ```hcl
  resource "oci_core_instance" "example_instance" {
    availability_domain = "Uocm:PHX-AD-1"
    compartment_id      = var.compartment_id
    shape               = "VM.Standard2.1"
    create_vnic_details {
      subnet_id = oci_core_subnet.example_subnet.id
    }
    source_details {
      source_type = "image"
      source_id   = "ocid1.image.oc1..xxxxxx" # Use valid image OCID
    }
    metadata = {
      ssh_authorized_keys = file("~/.ssh/id_rsa.pub")
    }
  }
  ```

#### Step 4: Initialize and Apply Terraform

- **Initialize Terraform:**
  ```bash
  terraform init
  ```
- **Plan Changes:**
  ```bash
  terraform plan
  ```
- **Apply Configuration:**
  ```bash
  terraform apply
  ```
- **Destroy Infrastructure (when done):**
  ```bash
  terraform destroy
  ```

### 6. Best Practices

- Use variables and outputs for flexibility and clarity.
- Organize code into logical files (provider, network, compute, variables, outputs).
- Store sensitive data securely.
- Use version control for all Terraform code.
- Regularly update and review state files and modules.

### 7. Summary Table: Terraform Workflow

| Step            | Command/Action      | Purpose                                   |
|-----------------|--------------------|-------------------------------------------|
| Initialize      | `terraform init`    | Set up working directory and plugins      |
| Plan            | `terraform plan`    | Preview changes before applying           |
| Apply           | `terraform apply`   | Provision or update resources             |
| Destroy         | `terraform destroy` | Remove all managed infrastructure         |

