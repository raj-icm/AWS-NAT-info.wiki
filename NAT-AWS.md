# Oro-Account

###  icm.unlisted-vpc

| Env  | NAT-Gateway ID          | VPC Name / ID                         | NAT Type | NAT Public IP   | NAT Private IP  | Subnet ID                    | Subnet Name                             | AZ          | Route Table ID            | Route Table Name                          | Elastic IP     |
|------|--------------------------|---------------------------------------|----------|------------------|------------------|-------------------------------|------------------------------------------|-------------|---------------------------|-------------------------------------------|----------------|
| Prod | nat-04a95cfc777443a34   | icm.unlisted-vpc/vpc-05eb1fcea1d26be84 | Public   | 13.234.233.135   | 10.200.13.234    | subnet-0a4da2c8e356d8484     | icm.unlisted-subnet-private1-ap-south-1a | ap-south-1a | rtb-008bb0a9eeae3dab9     | icm.unlisted-rtb-private1-ap-south-1a     | 13.234.233.135 |
| Prod | nat-0f33c790943a652a3   | icm.unlisted-vpc/vpc-05eb1fcea1d26be84 | Public   | 13.126.193.23    | 10.200.18.147    | subnet-041d05191a53435e1     | icm.unlisted-subnet-private2-ap-south-1b | ap-south-1b | rtb-0a03b1bc5fd4725ed     | icm.unlisted-rtb-private2-ap-south-1b     | 13.126.193.23  |



###  exchange-prod-vpc

| Env  | NAT-Gateway ID          | VPC Name / ID                         | NAT Type | NAT Public IP   | NAT Private IP  | Subnet ID                    | Subnet Name                             | AZ          | Route Table ID            | Route Table Name                          | Elastic IP     |
|------|--------------------------|---------------------------------------|----------|------------------|------------------|-------------------------------|------------------------------------------|-------------|---------------------------|-------------------------------------------|----------------|
| Prod | nat-0b0de2aa1daae3436   | exchange-prod-vpc/vpc-02a96f8f2c6bc35bf | Public   | 65.0.186.112   | 10.20.27.31   | Not Attached    | Not Attached | N/A | rtb-01a60dad1aee92dd8 | exchange-prod-pvt | 65.0.186.112|

### partner-vpc

| Env  | NAT-Gateway ID          | VPC Name / ID                         | NAT Type | NAT Public IP   | NAT Private IP  | Subnet ID                    | Subnet Name                             | AZ          | Route Table ID            | Route Table Name                          | Elastic IP     |
|------|--------------------------|---------------------------------------|----------|------------------|------------------|-------------------------------|------------------------------------------|-------------|---------------------------|-------------------------------------------|----------------|
| Prod | nat-04c83c3a6d306d1ee   | patner-vpc/vpc-068ac7507d31cde25 | Public   | 13.126.202.151   | 10.40.2.113   | subnet-0dcdc26b65411e3b2    | partner-private-subnet-1c | ap-south-1c | rtb-02af56d5a5f36bf8c  | partner-pvt-route | 13.126.202.151|

# ICVP Production

### valueplus-ngw-prod

| Env  | NAT-Gateway ID          | VPC Name / ID                         | NAT Type | NAT Public IP   | NAT Private IP  | Subnet ID                    | Subnet Name                             | AZ          | Route Table ID            | Route Table Name                          | Elastic IP     |
|------|--------------------------|---------------------------------------|----------|------------------|------------------|-------------------------------|------------------------------------------|-------------|---------------------------|-------------------------------------------|----------------|
| Prod | nat-05f5175a6933f5f6c   | valueplus-vpc-prod/vpc-045ee9c428db01dee | Public   | 13.202.186.37   | 10.21.1.133   | subnet-0dcdc26b65411e3b2    | valueplus-private-subnet-prod-1 valueplus-private-subnet-prod-2 | ap-south-1a ap-south-1b | rtb-08f6449d18066b7ff  | valueplus-private-route-table-prod | 13.202.186.37|






