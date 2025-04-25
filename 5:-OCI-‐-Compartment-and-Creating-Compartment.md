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
![image](https://github.com/user-attachments/assets/297428a6-ec17-47ee-8eb8-5a9121864ef9)


**2. Open the Navigation Menu**
- Click the *hamburger menu* (three horizontal lines) in the top-left corner.
- Then, click on **Compartments**.
![image](https://github.com/user-attachments/assets/fa4ba669-6fe5-4e6c-9c6c-3faaa3191ffc)

**3. Go to Identity & Security**
- Under the navigation menu, select **Identity & Security**.
![image](https://github.com/user-attachments/assets/bdd75b3d-19fb-4bb0-827e-073bfbbe4c2c)

**4. View Existing Compartments**
- You’ll see a list of compartments that exist in your tenancy.
- The root compartment (named after your tenancy) is created by default.
![image](https://github.com/user-attachments/assets/0912029f-7de7-4b91-a80e-7951e5b8fa73)

**5. Click ‘Create Compartment’**
- Click the **Create Compartment** button.
![image](https://github.com/user-attachments/assets/a371bb01-c16d-4925-bdef-a3c4f26ee54f)
![image](https://github.com/user-attachments/assets/d472fed5-5443-4e5c-97ee-5605ca716fc3)


**6. Fill in Compartment Details**
- **Name:** Enter a unique name (up to 100 characters; can include letters, numbers, periods, hyphens, and underscores).
- **Description:** Provide a brief description of the compartment’s purpose.
- **Parent Compartment:** By default, this is the root compartment, but you can select another compartment if you want to create a sub-compartment.
- **Tags (Optional):** Add tags if you want to organize and manage resources by business needs.
![image](https://github.com/user-attachments/assets/7cc255ea-1cb3-4c69-a54c-d09723c8c330)

**7. Create the Compartment**
- Click **Create Compartment** to finish.
![image](https://github.com/user-attachments/assets/f2122285-2fd7-4980-a700-7ab8bf4b25d0)

**8. (Optional) Set Policies**
- After creating the compartment, you may need to create policies to allow users and groups to access resources in this compartment.

**Example:**
1. Suppose your company has three departments: HR, IT, and Finance. 
1. You can create three top-level compartments named `HR`, `IT`, and `Finance` under the root compartment. 
1. Inside `HR`, you might create sub-compartments like `HR-Dev`, `HR-Test`, and `HR-Prod` for different environments.

**Note:** Compartments are essential for organizing and securing your OCI and OIC resources. Creating them is straightforward via the OCI Console, and they provide a foundation for access control and resource management across your cloud environment