# Region, Availability Domain and Fault Domain

Hierarchy as per below screenshot

<img width="457" height="462" alt="image" src="https://github.com/user-attachments/assets/34c18478-08dd-459c-b219-afbfe4368fea" />


## What is a Region?

1.A Region is a localized geographic area where OCI infrastructure is deployed.

2.Examples include Mumbai, Hyderabad, Frankfurt, London, etc.

3.Regions are independent of each other.

4.You select a region when deciding where to deploy your workload.

5.A region contains one or more Availability Domains.

## What is an Availability Domain (AD)?

1.An Availability Domain is one or more data centers within an OCI Region.

2.ADs are isolated from each other.

3.They have independent infrastructure such as power and cooling.

4.They are designed so that a failure affecting one AD is unlikely to affect another AD in the same region.

5.ADs within a region are connected by a low-latency, high-bandwidth network.

## What is a Fault Domain (FD)?

1.A Fault Domain is a grouping of hardware and infrastructure i.e nothing but a server, within an Availability Domain.

2.Each Availability Domain contains 3 Fault Domains.

3.Fault Domains help prevent multiple compute instances from being placed on the same underlying physical hardware.

4.A hardware failure or maintenance event affecting one Fault Domain does not affect instances in the other Fault Domains.