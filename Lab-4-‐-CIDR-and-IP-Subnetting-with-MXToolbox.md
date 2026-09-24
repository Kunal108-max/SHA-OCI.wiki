# CIDR and IP Subnetting

1.What is CIDR?

CIDR stands for Classless Inter-Domain Routing.

CIDR is used to represent IP networks.

The format is:
IP Address / Prefix Length

Example:

10.0.0.0/16

10.0.0.0 = network address

/16 = 16 bits are used for the network portion.

The remaining bits are used for host addresses.


2.Common CIDR Sizes

<img width="937" height="432" alt="image" src="https://github.com/user-attachments/assets/0ded6948-d30f-4652-bb72-008d7e42890d" />


3.What is Subnetting?

Subnetting means dividing a larger IP network into smaller networks.

Subnets help organize and isolate resources within a network.


# Use  CIDR/subnet calculator MXToolbox.

Test the following CIDRs:

10.0.1.0/24

<img width="1307" height="667" alt="image" src="https://github.com/user-attachments/assets/d11b1e1b-20c1-4072-933b-63b1b81db0b7" />


Network address: 10.0.1.0

First host address: 10.0.1.1

Last host address: 10.0.1.254

Broadcast address: 10.0.1.255

Total addresses: 256

Traditional usable host addresses: 254
