# VPC created
## 10.0.0.0/16, this mean 10.0 stay as it indecated the network. the last .0.0 are usable. 

# Subnet created
## this is breaking up the VPC network into subsections
### 10.0.1.0/24 10.0.1.1,10.0.1.1 etc    10.0.2.0/24 10.0.2.1, 10.0.2.2, etc

# Internet gatway setup this allows for the VPC to reach the internet

# route tables set up, this tells the instances how to get to the internet gateway

# Security group set up this says who or what is allowed to do what and from where
## RDP allowed on on my ip

# the way i think about networking
## Security groups = front door lock, IP = address, Subnet = neigborhood, VPC = city 
