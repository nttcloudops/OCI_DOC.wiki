## What is a Compartment in OIC (Oracle Integration Cloud)?

* A **compartment** in Oracle Cloud Infrastructure (OCI), which underpins Oracle Integration Cloud (OIC), is a logical container used to group and organize cloud resources such as compute instances, databases, and networking components. 
* Compartments help us manage access, security, and resource organization by allowing us to apply policies and permissions at the compartment level. 
* This structure enables us to isolate resources for different projects, departments, or environments (like Development, Test, and Production).

- **Key points:**
  - Every resource in OCI must belong to a compartment.
  - Compartments can be nested up to six levels deep, allowing for complex organizational hierarchies.
  - Access to resources in a compartment is controlled by policies.
  - Compartments are tenancy-wide, meaning they are available in all regions your tenancy subscribes to.

## Step-by-Step: How to Create a Compartment in OCI

**1. Log in to Oracle Cloud Console**
- Access your Oracle Cloud account.
![image](https://github.com/user-attachments/assets/4fd74101-8dd1-45af-b44e-4ec2b02f4907)


**2. Open the Navigation Menu**
- Click the *hamburger menu* (three horizontal lines) in the top-left corner.
![image](https://github.com/user-attachments/assets/91818b3b-cb55-4109-a6c6-449eb1857c47)


**3. Go to Identity & Security**
- Under the navigation menu, select **Identity & Security**.
- Then, click on **Compartments**.
![image](https://github.com/user-attachments/assets/44a5a1b2-fa47-4ff5-93bb-80f0f714dfcf)

**4. View Existing Compartments**
- You’ll see a list of compartments that exist in your tenancy.
- The root compartment (named after your tenancy) is created by default.
![image](https://github.com/user-attachments/assets/da4607ae-b310-4365-80eb-2e9e3d3c6b32)


**5. Click ‘Create Compartment’**
- Click the **Create Compartment** button.
![image](https://github.com/user-attachments/assets/d9b68c6b-45d7-44f1-aa91-911b9455315f)
![image](https://github.com/user-attachments/assets/e4f52a22-c366-48da-acb5-5b66177aea26)


**6. Fill in Compartment Details**
- **Name:** Enter a unique name (up to 100 characters; can include letters, numbers, periods, hyphens, and underscores).
- **Description:** Provide a brief description of the compartment’s purpose.
- **Parent Compartment:** By default, this is the root compartment, but you can select another compartment if you want to create a sub-compartment.
- **Tags (Optional):** Add tags if you want to organize and manage resources by business needs.
![image](https://github.com/user-attachments/assets/f65d91d3-5f05-4c27-b9dc-2bd9d9254c21)


**7. Create the Compartment**
- Click **Create Compartment** to finish.
![image](https://github.com/user-attachments/assets/e99a8a9f-450a-4ef5-ac07-4a11eb1e65f5)

**8. (Optional) Set Policies**
- After creating the compartment, you may need to create policies to allow users and groups to access resources in this compartment.

**Example:**
1. Suppose your company has three departments: HR, IT, and Finance. 
1. You can create three top-level compartments named `HR`, `IT`, and `Finance` under the root compartment. 
1. Inside `HR`, you might create sub-compartments like `HR-Dev`, `HR-Test`, and `HR-Prod` for different environments.

**Note:** Compartments are essential for organizing and securing your OCI and OIC resources. Creating them is straightforward via the OCI Console, and they provide a foundation for access control and resource management across your cloud environment