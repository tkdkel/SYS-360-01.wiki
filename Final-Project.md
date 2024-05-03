### Link to web app: 
[Kel's SYS360 Final](http://52.4.206.80/wordpress/)

# Part 1
The objective of part 1 of this project was to build a LAMP Stack in which the Database (MySQL) is on a separate server on a private subnet from the web server.

**<ins>Requirements:</ins>**
* Using a new (non-default VPC) with 2 subnets 
* Apache and PHP running on a free-tier EC2 Instance in the "public" subnet
* An EC2 SSH Jumpbox in the public subnet (used to SSH to other servers)
* A NAT Gateway in the Public Subnet (not pictured) 
* An EC2 MySQL server running on free-tier EC2 instance in the private subnet
* Security Groups:
  * Public Subnet
    * HTTP allowed from Internet only to EC2-Web
    * SSH allowed from Internet only to EC2-Jumpbox
  * Private Subnet
    * SSH only allowed from EC2-Jumpbox to EC2-MySQL

## Network Configuration
The first step was to configure networking for the LAMP stack. I started by configuring my VPCs in Services -> VPC -> Create VPC. I set up a new VPC with the following settings:
>NOTE: Anything not included in the config was left as the default option given by AWS

**VPC SETTINGS**
* Resources to create: `VPC only`
* Name tag: `KelFinal`
* IPv4 CIDR: `10.10.0.0/16`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/1475eb82-b2c5-4173-bbb9-b30b25631eb4)

Once I created the VPC, I moved on to creating the subnets in Services -> VPC -> Subnets. I needed one private and one public subnet. I started with the public subnet by clicking "Create subnet" and gave it the following settings:

**PUBLIC SUBNET SETTINGS**
* VPC ID: `KelFinal`
* Subnet name: `final-public`
* Availability Zone: `us-east-1a`
* IPv4 subnet CIDR block: `10.10.10.0/24`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/bd8392e1-a09d-42c5-82dd-6be4d5c6e603)

Then I added the private subnet with the following settings:

**PRIVATE SUBNET SETTINGS**
* VPC ID: `KelFinal`
* Subnet name: `final-private`
* Availability Zone: `us-east-1a`
* IPv4 subnet CIDR block: `10.10.15.0/24`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/c27dc3ed-064a-4643-8706-1f3d4f62054b)

Then I had to create the internet gateway in Services -> VPC -> Internet gateways. I clicked "Create internet gateway" and used the following settings:

**INTERNET GATEWAY SETTINGS**
* Name tag: `final-gateway`

Once created, I clicked on "Actions", then "Attach to VPC". I selected the `KelFinal` VPC and attached the internet gateway.

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/45a68bd7-37f6-42dc-87bd-3a598f18472c)

After that, I created elastic IPs in Services -> VPC -> Elastic IPs and allocated the elastic IP addresses with the default settings.
>NOTE: Be sure the Network border group is set to us-east-1

The allocation was repeated, so I had two allocations in total.

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/fe549ad5-40c8-49d3-bcf3-e1936ac72e75)

The last part of configuring the network was to set up routing. First, I set up a public routing table in Services -> VPC -> Route tables with the following settings:

**PUBLIC ROUTING TABLE SETTINGS**
* Name: `kel-public-table`
* VPC: `KelFinal`

Once it was created, I clicked on "Actions" -> "Edit subnet associations" and selected the `final-public` subnet. Then I went back to "Actions", but this time I clicked "Edit routes" -> "Add route". In this, I changed the destination to `0.0.0.0/0` and the target to `Internet Gateway - final-gateway`. 

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/f0625c80-65a9-42ce-b021-fb82cbc82345)

Similar to the public table, I set up a private table with the following settings:
**PRIVATE ROUTING TABLE SETTINGS**
* Name: `kel-private-table`
* VPC: KelFinal
Once it was created, I clicked on "Actions" -> "Edit subnet associations" and selected the `final-private` subnet.

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/769ee03f-99b0-48df-be1f-80ffb472eb59)

With that, my routing was done and I could move on to creating the instances.

## Instances
The LAMP stack would need three instances: a web instance, a mysql instance, and a jumpbox instance. All three instances were created in Services -> EC2 -> Instances -> Launch Instances. I started by creating a web instance with the following settings:

**WEB INSTANCE SETTINGS**
* Name: `web-kel`
* Application and OS Image: `Ubuntu, Ubuntu Server 22.04`
* Create new key pair: `finalkey`
* VPC: `KelFinal`
* Subnet: `final-public`
* Create security group: `sgpublic-kel`
* Primary IP (advanced network config): `10.10.10.25`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/831e2b7a-04fc-4b8d-8efe-e74be3eee6ad)

Then I set up a jumpbox instance with the following settings:

**JUMPBOX INSTANCE SETTINGS**
* Name: `jumpbox-kel`
* Application and OS Image: `Ubuntu, Ubuntu Server 22.04`
* Key pair name: `finalkey`
* VPC: `KelFinal`
* Subnet: `final-public`
* Security group: `sgpublic-kel`
* Primary IP (advanced network config): `10.10.10.30`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/ecf113ef-c71d-4c2a-a6c8-b48a3af7996a)

Lastly, I set up a mysql instance with the following settings:

**MYSQL INSTANCE SETTINGS**
* Name: `mysql-kel`
* Application and OS Image: `Ubuntu, Ubuntu Server 22.04`
* Key pair name: `finalkey`
* VPC: `KelFinal`
* Subnet: `final-private`
* Create security group: `sgprivate-kel`
* Primary IP (advanced network config): `10.10.15.60`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/a47c9580-1e7a-45cd-9d84-c1f517792a6c)

## Security Group Configuration
Both security groups created during the process of making the instances had to be edited. Both groups could be edited in Services -> EC2 -> Network & Security -> Security Groups. I started with editing the public security group.

**PUBLIC SECURITY GROUP SETTINGS**  
<ins>Inbound rules:</ins>  
* Type: `SSH`
  * Source: `Custom (10.10.10.30/32)`
* Type: `HTTP`
  * Source: `Anywhere-IPv4`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/07959544-7231-4d9b-823e-abf8b4c61ecf)

Then I edited the private security group:

**PRIVATE SECURITY GROUP SETTINGS**  
<ins>Inbound rules:</ins>  
* Type: `SSH`
  * Source: `Custom (10.10.10.30/32)`
* Type: `MYSQL/Aurora`
  * Source: `Custom (10.10.10.25/32)`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/d8583443-ffd4-44cc-9080-44e38f01e1ef)

This is where I realized that I needed a different security group for `jumpbox-kel`, so I created a new security group called `jumpbox-public` with an inbound SSH rule with a source of anywhere-IPv4. Then I went to my jumpbox instance and under "Actions" -> "Security" -> "Change security groups", I changed the security group to `jumpbox-public`.

## NAT Gateway
Once the security groups were edited, I had to add a NAT gateway instance to my public subnet and configure the routing table for the private subnet to route internet traffic through the NAT Gateway. I started by creating the NAT gateway in Services -> VPC -> NAT gateways -> Create NAT gateway. It had the following settings:

**NAT GATEWAY SETTINGS**
* Name: `NATgateway-public`
* Subnet: `final-public`
* Elastic IP allocation ID: Click "Allocate Elastic IP"

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/c68fe699-9277-4e7c-ab78-2cd82148b554)

Then I updated the private route table in Services -> VPC -> Route tables. Under "Actions" -> "Edit routes", I added the following route:
* Destination: `0.0.0.0/0`
* Target: NAT Gateway
  * nat-013915f14c76e7072

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/4798071e-ac3d-4a97-bae7-4edd61becb71)

## LAMP Configuration
Before SSHing into any of the instances, I had to associate elastic IPs. In Services -> EC2 -> Network & Security -> Elastic IPs, there were 2 unassociated IPs. I selected one of them and under "Actions" -> "Associate Elastic IP address", I was able assign the IP to `web-kel`. I assigned the remaining unassociated IP to `jumpbox-kel`.

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/c1d27655-d335-42c6-8670-c6af56b39913)

Then I had to navigate to my SQL instance via SSH. I started by copying the private key onto `jumpbox-kel`:
```
scp -i .\Downloads\finalkey.pem .\Downloads\finalkey.pem ubuntu@52.4.55.208:/home/ubuntu
```
Then I connected to `jumpbox-kel` and changed the keyfiles permissions:
```
ssh -i .\Downloads\finalkey.pem ubuntu@52.4.55.208
chmod 400 finalkey.pem
```

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/c6e25358-4469-4b44-90e5-875b5a702a0b)

From there, I connected to `mysql-kel`:
```
ssh -i finalkey.pem ubuntu@10.10.15.60
```

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/2d8f5d70-8cbe-494d-b82f-3806cf1489eb)

Once I was in `mysql-kel`, I had to setup mysql-server and connect to it:
```
sudo apt install mysql-server
sudo mysql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root';
exit
sudo mysql_secure_installation # Connect with the password 'root', answer no to validating password component, yes to the rest of the options
mysql -u root -p
```
Then I set up a database and user for WordPress:
```
CREATE DATABASE wordpress_db;
CREATE USER 'wp_user'@'10.10.10.25' IDENTIFIED BY 'password';
GRANT ALL ON wordpress_db.* TO 'wp_user'@'10.10.10.25';
FLUSH PRIVILEGES;
exit
```
Then I set mysql to listen for remote connections by editing the 'bind-address' line in `/etc/mysql/mysql.conf.d/mysqld.cnf`:
```
bind-address = 10.10.15.60
```

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/391c904e-770a-42c1-86c3-ebd6605f2def)

Once I saved the edits, I restarted mysql with `sudo systemctl restart mysql.service` and exited back to the jumpbox. From the jumpbox, I connected to to `web-kel`:
```
ssh -i finalkey.pem ubuntu@10.10.10.25
```
Then I installed apache:
```
sudo apt update
sudo apt install apache2
sudo systemctl start apache2
sudo systemctl enable apache2
```
I made sure apache installed correctly by going to `web-kel`'s elastic IP at http://52.4.206.80.

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/30ec5524-4d98-4f11-85d0-6b57c9df5e2e)

Then I installed PHP and WordPress on `web-kel`:
```
sudo apt install php libapache2-mod-php php-mysql
cd /tmp && wget https://wordpress.org/latest.tar.gz
tar -xvf latest.tar.gz
sudo cp -R wordpress /var/www/html/
sudo chown -R www-data:www-data /var/www/html/wordpress/
sudo chmod -R 755 /var/www/html/wordpress/
sudo mkdir /var/www/html/wordpress/wp-content/uploads
sudo chown -R www-data:www-data /var/www/html/wordpress/wp-content/uploads/
```
After PHP and WordPress were installed, I went to http://52.4.206.80/wordpress, which made the WordPress setup pop up.

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/9fad2648-8b42-4833-88ef-8b124486202f)

I filled out the first step of the setup with the following:
* Database Name: `wordpress_db`
* Username: `wp_user`
* Password `password`
* Database Host: `10.10.15.60`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/d775417c-1fc3-42c7-933d-41cc13fc2b04)

Then I ran the installation and put in the following information: 
* Site Title: `Kel's Final`
* Username: `wp-kel`
* Password: `password`
* Email: `school email`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/3a8007ac-14ba-4e1e-8240-828d2af553ab)

This allowed me to install WordPress and log in. I set up a theme quickly and was able to view my WordPress page.

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/9d715ae6-4fc4-46a1-8db2-f54d31d750bc)

## Other Screenshots
1. Web Server (pub subnet) - successful netcat to Database Server on tcp/3306
  ![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/5997e73b-e02d-465c-8fdc-138daca7c527)

2. Jump Box (pub subnet) - Unsuccessful netcat to Database server on tcp/3306
  ![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/bd8732c0-44b3-4cb1-8181-77d923133867)

3. Jump box to database server - successful ssh
  ![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/3e54415e-1f98-40d7-9bbf-b9e5fdea79cc)

4. Web server to Database server - unsuccessful ssh 
  ![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/7f49738e-4c9a-488a-a288-b59443438518)

# Part 2
The goal for part to was to enhance monitoring, auditing, and security in your environment with CloudWatch, CloudTrail and TLS.

**<ins>Requirements</ins>**
* CloudWatch for Instance Metrics
  * Detailed monitoring for Web and DB instances
  * Basic Monitoring for JumpBox
* CloudWatch Alarms
  * Set CloudWatch Alarms for instance thresholds
* CloudTrail for AWS auditing
  * Configure Cloudtrail to audit Management and Insight Events
  * Log CloudTrail to CloudWatch

## CloudWatch for Instance Monitoring
To start part 2, I had to set up detailed monitoring for `web-kel` and `mysql-kel`. In Services -> EC2 -> Instances, I right-clicked `mysql-kel` and went to "Monitor and troubleshoot" -> "Manage detailed monitoring". I enabled it and clicked "Confirm", then repeated the process with `web-kel`.

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/9163d8bf-4277-4934-849e-eb0a26f74b78)
![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/321295b2-149d-477f-b28d-9a0868820f29)

## CloudWatch Alarms
I looked into some useful CloudWatch Alarms and found an Amazon AWS document called [Best Practice Alarm Recommendations for AWS services](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Best-Practice-Alarms.html) that showed me a way to get recommended alarms based on my environment. In Services -> CloudWatch -> Metrics -> All Metrics, there was a Metrics section with a toggle for "Alarm recommendations". I toggled it and looked through the categories, and chose three alarms that I thought would be useful. I created the alarms by opening the category, choosing a metric, and picking a rule from the dropdown. The alarms I implemented were:
* NATGateway
  * NAT Gateway Metrics
    * PacketsDropCount
* EC2
  * Per-Instance Metrics
    * CPUUtilization (jumpbox)
* EC2
  * Per-Instance Metrics
    * StatusCheckFailed (web)

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/23a1e844-d633-43d3-a71b-db51cfcafe13)
![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/3cbc296b-b003-41f1-a052-f8c7af140085)

I also created a little dashboard so I could see the alarm statuses and metrics at the same time. 

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/f1fbd5f1-fa61-4ae8-ae13-58aadff1c209)

## CloudTrail for AWS Auditing
The last task for the final was to create a trail to audit management and insight events. In Services -> CloudTrail -> Create trail, I created a trail with the following settings:

**CLOUDTRAIL SETTINGS**
* Trail name: `final-trail`
* Storage location: `Create new S3 bucket`
* Trail log bucket and folder: `bucket-kel`
* Log file SSE-KMS encryption: `disabled`
* Insight events: `enabled`

![image](https://github.com/tkdkel/SYS-360-01/assets/71239751/7dd5e5cc-648c-4300-8338-e22042b34be6)

Then I sat and waited about 15-20 minutes for logs to go through. 

## Issues Encountered
I'm unsure of what went wrong here, but I have been unable to see any of my logs, despite having them enabled and __most likely__ set up correctly. It's definitely possible that I went wrong somewhere and it was small enough of an error that I didn't notice it, so I'll have to go back tomorrow to look through this section specifically to see if I can find what's wrong. The lack of logs has somewhat stopped me dead in my tracks for the project, since it was the last section I had to do. For now, this is as far as I've gotten.  