Server Need an IP Address -

A server needs an IP address to communicate with other servers or devices over a network.

An IP address acts like a unique address for the server on the network.

When one server wants to communicate with another server, it uses the destination server's IP address to identify where the data needs to go.


IP contains 4 octets

Example:

192.168.1.10


Each IP address has:

4 octets × 8 bits = 32 bits


Each octet has 8 binary positions: 128, 64, 32, 16, 8, 4, 2, 1.


Example 1: 192

We need to make 192: 128 + 64 = 192

Therefore:

128 64 32 16 8 4 2 1

1 1 0 0 0 0 0 0

So: 192 = 11000000

Example 2: 168

We need to make 168: 128 + 32 + 8 = 168

Therefore:

128 64 32 16 8 4 2 1

1 0 1 0 1 0 0 0

So: 168 = 10101000

Example 3: 10

We need to make 10:

8 + 2 = 10

Therefore:

128 64 32 16 8 4 2 1

0 0 0 0 1 0 1 0

So: 10 = 00001010

Therefore, our complete IP becomes  192.168.1.10  =  11000000.10101000.00000001.00001010


Take:

192.168.1.0/24


The /24 means:

24 bits = Network portion

8 bits = Host portion

Because IP has 32 bits:

32 − 24 = 8 host bits

192.168.1.0/24

11000000.10101000.00000001.00000000

|-------- Network: 24 bits --------| Host: 8 bits |


Number of IPs = 2^(host bits)

For /24:

Host bits = 32 − 24 = 8

Therefore:

2⁸ = 256 IP addresses

So /24 has 256 addresses.

The range is:  192.168.1.0 → 192.168.1.255


Convert /24 into a subnet mask

Each octet has 8 bits:  11111111.11111111.11111111.00000000

Convert each octet:

11111111 = 255
11111111 = 255
11111111 = 255
00000000 = 0

Therefore:

Subnet mask = 255.255.255.0