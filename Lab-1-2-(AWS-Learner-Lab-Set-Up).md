# AWS Learner-Lab Set-Up
## Process
### Creating a Key Pair
>AWS uses public-key cryptography to secure the login information for your instance. A Linux instance has no password; you use a key pair to log in to your instance securely. You specify the name of the key pair when you launch your instance, then provide the private key when you log in using SSH. You can create new key pairs using the Amazon EC2 console.

Once I started up my lab, I went to the Amazon EC2 Console via the "Services" tab. Under "Network and Security", there was a Key Pairs section where I could create a key pair. I saved my key under the name `lab1-2` and saved it as a .pem file since I was using SSH.
>NOTE: Use a .psk if you're connecting via PuTTy

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/160ea34c-a1dd-40b7-9df8-c2c6cfeb259a)

### Creating a Security Group
>Security groups act as a firewall for associated instances, controlling both inbound and outbound traffic at the instance level. You must add rules to a security group that enables you to connect to your instance from your IP address using SSH. You can also add rules that allow inbound and outbound HTTP and HTTPS access from anywhere.

To create a least-privilege security group, I started by double-checking the region I was in (top right corner of AWS Console). The region needs to be the same as the one the key pair was created in. 

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/605571a3-a0ac-4829-a305-dfa9f41dae01)

Then, from the navigation pane I went to the "Security Groups" tab under Networks and Security. From there, I could create a security group. For the basic details, I gave it the name `lab1-2_SG_useast1`. Then I chose the default VPC for my region.

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/fabba7ea-0f16-419e-9653-0660e76f9c22)

In the Inbound rules section, I created the following rules:
* HTTP with the source set to anywhere (0.0.0.0/0)
* HTTPS with the source set to anywhere (0.0.0.0/0)
* SSH with the source set to my IP
  >NOTE: Instead of using the IP it gave me, I chose Custom and set it to the public IPv4 address of my network in CIDR notation (184.171.145.0/24)

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/3f7937f1-5fea-47ac-8c6c-050ac563488d)

Once the Inbound rules were done, I created the Security Group.

## Deliverables
**1. Screenshot of your console showing a key pair was created**

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/a854a5c9-e3f5-4da1-8be2-e192a3056b67)

**2. Screenshot showing security group created**

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/3d6ac34d-a829-4b2b-a44a-3ed64508795a)
 
