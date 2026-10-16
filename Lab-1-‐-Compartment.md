# OCI Compartments

## Definition

A Compartment is a logical container within an OCI tenancy.

Compartments are used to organize and isolate cloud resources.

Resources such as Server instances, Networks, databases, and storage can be placed inside compartments.

# Create a Compartment in OCI — Console

Step 1: Open OCI Console

Log in to your OCI account.

Click the **Burger Menu** in the top-left(as highlighted in below screenshot).

<img width="1891" height="662" alt="image" src="https://github.com/user-attachments/assets/f1bc0797-d984-4fa1-a752-5e554c597df2" />


Step 2: Open Compartments

Go to: Identity & Security → Compartments

<img width="1857" height="615" alt="image" src="https://github.com/user-attachments/assets/5d6e067f-3316-48f4-8de9-db853c8772d7" />


You will see the compartments that your account has permission to access, by default its a root compartment .

<img width="1537" height="472" alt="image" src="https://github.com/user-attachments/assets/785d3510-5a7c-4a2c-b7ad-68aa7b64ed36" />


Step 3: Click "Root Compartment"

If you want to create the compartment directly under your root tenancy, click: Root tenancy compartment.

<img width="1537" height="472" alt="image" src="https://github.com/user-attachments/assets/130f6e3d-e32b-453c-a362-00a9ac0570b5" />


Step 3: Create child compartments - Compute & storage, Network

<img width="1502" height="707" alt="image" src="https://github.com/user-attachments/assets/68b9483a-f839-46e6-9b2d-6541630cc5c7" />

We will first create app compartment (Hub_compartment) under parent root compartment.

<img width="1910" height="729" alt="image" src="https://github.com/user-attachments/assets/74412415-5b5e-4281-8b1f-ce8cca9f1a9a" />


Now, we will click on **Test Compartment** and will create more child compartment under it.

<img width="1531" height="750" alt="image" src="https://github.com/user-attachments/assets/efa93119-0cfc-480f-bfb9-d7a8bef60107" />


<img width="1577" height="786" alt="image" src="https://github.com/user-attachments/assets/4fffacbe-c713-4bdf-88aa-ae37bb0aae06" />


The Test compartment was successfully created with compute & storage, network services as child compartments in my OCI tenancy.

Hence ,created 3 layers - Root, app ,child compartments.




