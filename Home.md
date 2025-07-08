
## NAT Gateway details of All AWS accounts

### ORO-ACCOUNT

In `icm.unlisted-vpc`, there are 2 NAT Gateways, each placed in a different Availability Zone for high availability.

| Env  | NAT-Gateway ID'S         | VPC Name / ID                          | NAT Type | NAT Public IP  | NAT Private IP | Subnet ID                  | Subnet Name                              | AZ          | Route Table ID          | Route Table Name                             | Elastic IP      |
|------|---------------------------|----------------------------------------|----------|----------------|----------------|----------------------------|-------------------------------------------|-------------|--------------------------|----------------------------------------------|-----------------|
| Prod | nat-04a95cfc777443a34    | icm.unlisted-vpc/vpc-05eb1fcea1d26be84 | Public   | 13.234.233.135 | 10.200.13.234  | subnet-0a4da2c8e356d8479  | icm.unlisted-subnet-private1-ap-south-1a | ap-south-1a | rtb-008bb0a9eeae3dab9    | icm.unlisted-rtb-private1-ap-south-1a        | 13.234.233.135  |
| Prod | nat-0f33c790943a652a3    | icm.unlisted-vpc/vpc-05eb1fcea1d26be84 | Public   | 13.126.193.23  | 10.200.18.147  | subnet-041d05191a5343542  | icm.unlisted-subnet-private2-ap-south-1b | ap-south-1b | rtb-0a03b1bc5fd4725ed    | icm.unlisted-rtb-private2-ap-south-1b        | 13.126.193.23   |
