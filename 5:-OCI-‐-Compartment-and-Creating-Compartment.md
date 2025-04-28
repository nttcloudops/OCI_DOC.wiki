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
![image](https://github.com/user-attachments/assets/140db19c-4c8a-4e53-b0e0-5afbf5d377ac)

**2. Open the Navigation Menu**
- Click the *hamburger menu* (three horizontal lines) in the top-left corner.
![image](https://github.com/user-attachments/assets/c907a58e-864a-4415-89e8-eb469d172647)

**3. Go to Identity & Security**
- Under the navigation menu, select **Identity & Security**.
- Then, click on **Compartments**.
![image](https://github.com/user-attachments/assets/3eeaf60d-fe43-45ab-a3ac-fdaf637c1e1d)

**4. View Existing Compartments**
- You’ll see a list of compartments that exist in your tenancy.
- The root compartment (named after your tenancy) is created by default.
![image](https://github.com/user-attachments/assets/ea4aba36-c136-4519-bcc4-adaef339cfae)

**5. Click ‘Create Compartment’**
- Click the **Create Compartment** button.
![image](https://github.com/user-attachments/assets/79e640f8-c02c-4b7b-94ad-ff3325389af8)

![image](https://github.com/user-attachments/assets/573c1d44-da76-4e1c-8979-551be93a8916)

**6. Fill in Compartment Details**
- **Name:** Enter a unique name (up to 100 characters; can include letters, numbers, periods, hyphens, and underscores).
- **Description:** Provide a brief description of the compartment’s purpose.
- **Parent Compartment:** By default, this is the root compartment, but you can select another compartment if you want to create a sub-compartment.
- **Tags (Optional):** Add tags if you want to organize and manage resources by business needs.
![image](https://github.com/user-attachments/assets/4460e7ea-1f31-40df-ad75-356735c6369f)

![image](https://github.com/user-attachments/assets/711bd89f-309f-4f34-8a57-4a448798771f)

**7. Create the Compartment**
- Click **Create Compartment** to finish.


**8. (Optional) Set Policies**
- After creating the compartment, you may need to create policies to allow users and groups to access resources in this compartment.

**Example:**
1. Suppose your company has three departments: HR, IT, and Finance. 
1. You can create three top-level compartments named `HR`, `IT`, and `Finance` under the root compartment. 
1. Inside `HR`, you might create sub-compartments like `HR-Dev`, `HR-Test`, and `HR-Prod` for different environments.

**Note:** Compartments are essential for organizing and securing your OCI and OIC resources. Creating them is straightforward via the OCI Console, and they provide a foundation for access control and resource management across your cloud environment