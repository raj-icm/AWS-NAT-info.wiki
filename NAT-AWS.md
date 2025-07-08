# NAT Gateway details of All AWS accounts

*Sainikhil-ICM edited this page 1 hour ago · [56 revisions]()*

## ORO-ACCOUNT

In icm.unlisted-vpc, there are 2 NAT Gateways, each placed in a different Availability Zone for high availability.

| AT Private IP | Subnet ID | Subnet Name | AZ | Route Table ID | Route Table Name | Elastic IP |
|---------------|-----------|-------------|----|-----------------|--------------------|------------|
| 200.13.234 | subnet-04a4da2c8e356d8479 | icm.unlisted-subnet-private1-ap-south-1a | ap-south-1a | rtb-008bb09e9eae3dab9 | icm.unlisted-rtb-private1-ap-south-1a | 13.234.233.135 |
| 200.18.147 | subnet-041d05191a534542 | icm.unlisted-subnet-private2-ap-south-1b | ap-south-1b | rtb-0a03b1bc5fd4725ed | icm.unlisted-rtb-private2-ap-south-1b | 13.126.193.23 |