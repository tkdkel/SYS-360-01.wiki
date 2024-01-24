# Accessing the AWS Sandbox
## Steps Taken
To start the lab, I hit the "Start Lab" button in the top right corner. It took a few minutes to load my lab. 

![image](https://github.com/tkdkel/SYS-360/assets/71239751/3ce6cfe1-aee9-4ea0-bf03-9bbfe3ff1958)

Then I hit the "AWS" button, which brought me into the lab.

![image](https://github.com/tkdkel/SYS-360/assets/71239751/04e9c74f-e3cc-410e-a7f4-dda12e98c468)

In the original tab, there was a terminal where I could run commands. The first command I ran was `aws sts get-caller-identity`.

![image](https://github.com/tkdkel/SYS-360/assets/71239751/56c3f6ca-811d-45aa-b13d-39548953e8e0)

Then I had to launch a new instance via the EC2 Instances tab. I set the instance up by doing the following:
1. Set the name to `ec2-kel`
2. Set Application to Amazon Linux
3. Set Instance Type as t2.micro
4. Generated a default key pair (vockey)
5. Created a security group that allowed SSH traffic from anywhere

After this, I launched the instance, which I could see in the Instances tab. 

![image](https://github.com/tkdkel/SYS-360/assets/71239751/7765e843-6119-472f-81ec-899f5d53c0ed)

This allowed me to gain access through SSH in Powershell. Once I downloaded the .pem file, I opened Powershell and ran the command `ssh -i .\labsuser.pem ec2-user@54.224.1.115`.

## Deliverables
**1. Screenshot of AWS Console from Sandbox**

![image](https://github.com/tkdkel/SYS-360/assets/71239751/759b95a6-953e-433a-8508-6dc8ae2be445)

**2. Screenshot of output from "aws sts get-caller-identity" from terminal**

![image](https://github.com/tkdkel/SYS-360/assets/71239751/e3bfcf8c-d63a-43b0-9b66-3a4ebcdf551f)

**3. Screenshot of AWS console showing instance running**

![image](https://github.com/tkdkel/SYS-360/assets/71239751/80f8c729-f52e-48b8-8934-1e1d823a1b54)

**4. Screenshot of successful SSH access through powershell**

![image](https://github.com/tkdkel/SYS-360/assets/71239751/35b4eeac-699f-4271-8a0a-168b3a7b3181)

