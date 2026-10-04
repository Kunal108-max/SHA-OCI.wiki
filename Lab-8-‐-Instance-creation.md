# What is instance in OCI

In OCI, an instance is basically a virtual computer/server running in Oracle's cloud.


# Steps to create an instance in OCI

1.Click on burger menu then click on compute and instance option

<img width="1365" height="662" alt="image" src="https://github.com/user-attachments/assets/ded5b53e-6705-432a-8254-31770f2c1dbd" />


2.Select compute and storage compartment, click on create instance

<img width="1891" height="427" alt="image" src="https://github.com/user-attachments/assets/e049c1a7-7c3a-4ad3-8093-5854c316dc2e" />


3.Enter instance name and select AD availability domain which defines data centers in the region.

<img width="1897" height="702" alt="image" src="https://github.com/user-attachments/assets/44b3da89-6244-4683-8f21-14cddf233b68" />


4.By clicking on advance option, we can select server types.

On demand capacity - This are widely used servers. Cost saving as billing depends on working hours.

Preemptible capacity - This are rarely used ,This servers are in use but after sometime they might not be in use due to many factors then at that time such servers are rented out. Service providers generally has all access as well this might affect client work.

Capacity reservation - Generally good option for testing or small scale work. In this case, add on instances or other add on configurations are not allowed.

Dedicated host - Very high cost, Providers provides services dedicated to one user at a time irrespective its in use or not.

Compute cluster - This is a specialized option for high-performance computing (HPC) workloads requiring very high bandwidth and very low latency between compute instances.
You don't need this for a normal Linux learning server.


<img width="1360" height="417" alt="image" src="https://github.com/user-attachments/assets/6b2debc3-a3b6-46e7-bf88-1f9ea363ad41" />


5.Select image means operating system and OS version .Click on change

<img width="1688" height="466" alt="Screenshot 2026-10-05 004935" src="https://github.com/user-attachments/assets/15163b61-d376-47c0-995a-54ffce9d37e3" />


<img width="1375" height="717" alt="image" src="https://github.com/user-attachments/assets/44bb67ba-31e9-4c7b-877d-7ee8891f60f3" />


Click on select image

<img width="1471" height="742" alt="image" src="https://github.com/user-attachments/assets/3d62e4a7-683e-4e2c-b3f1-5d63d3415529" />


6.Select shape means changing configurations  as per requirement and also one can change number of cpu's and memory

<img width="1451" height="666" alt="Screenshot 2026-10-05 010518" src="https://github.com/user-attachments/assets/626b1063-8865-4168-be69-7d24907feb4e" />


7.In network tab, select existing VCN network as we have created VCN for network. select public subnet for the same

<img width="1287" height="653" alt="Screenshot 2026-10-05 011339" src="https://github.com/user-attachments/assets/b936e9ac-217c-4bf9-9aa3-66572c5921ec" />


8.Add SSH keys as generate new pair, once generated this same pair can be used to connect every time for new instance by selecting upload option.

 also click on Generate public and private key.

<img width="1841" height="607" alt="image" src="https://github.com/user-attachments/assets/8bc0996d-1c12-448b-8692-32c4bab088ef" />


9.Click on Next

<img width="1860" height="826" alt="image" src="https://github.com/user-attachments/assets/41a30a49-9d5a-4c1d-a3e8-9b68ca8d8cc3" />


10.Review and click on create

<img width="1847" height="683" alt="image" src="https://github.com/user-attachments/assets/dd1d7008-5b0d-438a-9037-dddb4307f898" />


Instance is created

<img width="1600" height="380" alt="image" src="https://github.com/user-attachments/assets/47d499c6-5f38-4be8-8012-412856d55685" />













