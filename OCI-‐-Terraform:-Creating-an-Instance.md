# Steps to create an Instance using terraform

## Step 1: Initiate a Resource Plan
### Open the code editor in OCI and create a file within a folder named 'terraform'.
<img width="635" height="471" alt="image" src="https://github.com/user-attachments/assets/1c107c34-b03f-456a-a249-cd9186d90013" />

### create a file named import.tf
<img width="1121" height="571" alt="image" src="https://github.com/user-attachments/assets/857b7cf9-985a-4fd6-9d62-74285c5c23e7" />

### Add the script in the import.tf file.
`import {
  to = oci_core_instance.testinstance
  id = "ocid1.instance.oc1.iad.anuwcljtgnxa3myc3d6ixwoyfzihsxkzwf6gghvblcwfb3rvggwyzxsk2n4a"
}`
<img width="1121" height="259" alt="image" src="https://github.com/user-attachments/assets/223db11b-c7e7-42f1-a981-09aaa6eb8ac0" />

### Next, Right click on import.tf file and select open in integrated terminal.
<img width="1121" height="349" alt="image" src="https://github.com/user-attachments/assets/d796e791-ad46-4732-8535-f6ad69a6b2b1" />

<img width="951" height="438" alt="image" src="https://github.com/user-attachments/assets/740e0892-65b2-4d74-ac1c-bc87f60dc9e4" />

### Run `terraform init` command to initialize Terraform configuration file.

<img width="980" height="378" alt="image" src="https://github.com/user-attachments/assets/60186226-a928-409a-90e6-369e13488f94" />

### we notice that Terraform is initialized now
<img width="1344" height="823" alt="image" src="https://github.com/user-attachments/assets/8855cd6f-2397-4be0-8a47-11d6c2dbd4ac" />

### Now, Run command `terraform plan --generate-config-out=generated.tf` that creates an execution plan and it saves the resulting configuration of the plan into a new file called generated.tf.


