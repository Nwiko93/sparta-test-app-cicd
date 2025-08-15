- [tech-508-sparta-app](#tech-508-sparta-app)
  - [Prov app commands](#prov-app-commands)
  - [Extra notes app:](#extra-notes-app)
    - [Finding pid using 3000/ Killing it](#finding-pid-using-3000-killing-it)
    - [Why are we killing processes using port 3000](#why-are-we-killing-processes-using-port-3000)
- [Database script](#database-script)
  - [Extra notes database:](#extra-notes-database)
    - [`sed` command](#sed-command)
    - [Reverse Proxy](#reverse-proxy)
- [Scripting](#scripting)
- [User Data](#user-data)
- [Levels of automation for deploying VMs](#levels-of-automation-for-deploying-vms)
- [Creating an AMI](#creating-an-ami)
  - [Creating AMI for Database](#creating-ami-for-database)
  - [Repeat the process for the app vm](#repeat-the-process-for-the-app-vm)
    - [run-app-only.sh](#run-app-onlysh)
- [AWS auto scaling groups](#aws-auto-scaling-groups)
  - [Vertical scaling](#vertical-scaling)
  - [Horizontal scaling](#horizontal-scaling)
  - [How to deploy the Sparta app with High availability and Scaling using an AWS Auto Scaling Group](#how-to-deploy-the-sparta-app-with-high-availability-and-scaling-using-an-aws-auto-scaling-group)
  - [Create a Launch Template](#create-a-launch-template)
- [VPC](#vpc)
  - [What is a VPC](#what-is-a-vpc)
  - [Custom VPC](#custom-vpc)
- [Architecture for custom VPC to deploy Sparta app with better database security (Diagram)](#architecture-for-custom-vpc-to-deploy-sparta-app-with-better-database-security-diagram)
- [Create a custom VPC](#create-a-custom-vpc)
  - [Custom VPC step by step:](#custom-vpc-step-by-step)
  - [Creating a Dashboard](#creating-a-dashboard)


## About the app
- "app" folder stores Sparta app
- uses Node JS v20
# tech-508-sparta-app


Note: This removes need for using user input: `DEBIAN_FRONTEND=noninteractive`

## Prov app commands

1) Update packages 
   - `sudo DEBIAN_FRONTEND=noninteractive apt-get update`
  
2) Download and install updated packages 
   - `sudo DEBIAN_FRONTEND=noninteractive apt upgrade -y`

Note: The "-y" is to avoid user input 

Note: This removes need for using user input: Usually combined with apt-get commands  `DEBIAN_FRONTEND=noninteractive`

3) Install nginx
   - `sudo DEBIAN_FRONTEND=noninteractive apt-get install nginx -y`

4) Create "sites-available/default backup"
   - `sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak`

5) Restart nginx
   - `sudo systemctl restart nginx`

6) Automate reverse proxy using sed command
   - `sudo sed -i '/location \/ {/a \        proxy_pass http://localhost:3000;' /etc/nginx/sites-available/default`
  
7) Install node.js
   - `sudo DEBIAN_FRONTEND=noninteractive bash -c "curl -fsSL https://deb.nodesource.com/setup_20.x | bash -" && \ `
   - `sudo DEBIAN_FRONTEND=noninteractive apt-get install -y nodejs`

8) pm2 install 
    - `sudo npm install -g pm2`

9)  Check the PM2 version to confirm it installed correctly
    - `pm2 -v`
  
10) Git clone the repo containing app information
    - `git clone https://github.com/Nwiko93/tech-508-sparta-app.git repo`

Note: Added "repo" at the end of the syntax to clone the repo into a folder named repo which stores the app information.

9) cd into app folder
    - `cd repo/app`

10) Set envronment variable 
    - `export DB_HOST=mongodb://<Private IPv4>/posts`

Note: run before npm install

11) Run npm install 
   - `npm install`

12) Kill app using pm2
    - `pm2 kill`
13) Start app using pm2
    - `pm2 start app.js`









## Extra notes app:

Note: The "-y" is to avoid user input 

Note: This removes need for using user input: Usually combined with apt-get commands  `DEBIAN_FRONTEND=noninteractive`

### Finding pid using 3000/ Killing it 
- PID=$(sudo lsof -t -i:3000)    To find 3000 process assign it to $PID variable
- sudo kill $PID        will kill the process

### Why are we killing processes using port 3000
The reason we're killing the process running on port 3000 is because nodejs is using it.

Personally I installed node.js before installing nginx. When trying to install nginx before node it would freeze. When I installed nginx after node.js, it installed.





# Database script 

1) Update packages
    - `sudo DEBIAN_FRONTEND=noninteractive apt-get update`

2) Install packages 
    - `sudo DEBIAN_FRONTEND=noninteractive apt upgrade -y`


Note: Following commands found here <https://www.mongodb.com/docs/v7.0/tutorial/install-mongodb-on-ubuntu/>

1) Import the public key
   - `sudo apt-get install gnupg curl`

2) To import the MongoDB public GPG key, run the following command: - 2nd time it asks to overwrite: add an --yes to be sure 
    - `curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor --yes`

3) Create the list file
   - `echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list`

4) Reload the package database
   - `sudo apt-get update`

5) Install MongoDB Community Server. (Specific Release)
   - `sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
   mongodb-org=7.0.22 \
   mongodb-org-database=7.0.22 \
   mongodb-org-server=7.0.22 \
   mongodb-mongosh \
   mongodb-org-shell=7.0.22 \
   mongodb-org-mongos=7.0.22 \
   mongodb-org-tools=7.0.22 \
   mongodb-org-database-tools-extra=7.0.22`

6)   Check if MONGODB is working
    - `sudo systemctl status mongod`

7)    Open the mongo.conf (it is in the etc folder)
    - `cd /etc/mongodb.conf`

8)    Create a backup for the mongod.conf
    - `sudo cp mongod.conf mongod.conf.bk`

9)    Change bindIP to 0.0.0.0 inside /etc/mongod.conf use "sed" to do it without user input
    - `sudo -i 's/bindIp: 127.0.0.1/bindIp: 0.0.0.0/' /etc/mongod.conf
echo "bindIP update`

1)    Start mongodb
    - `sudo systemctl start mongod`

2)    Launch on Startup 
    - `sudo systemctl enable mongod`




## Extra notes database:

### `sed` command

This is changes the bindIp number from 127 ... to 0.0.0.0.
`sudo sed -i 's/bindIp: 127.0.0.1/bindIp: 0.0.0.0/' /etc/mongod.conf`

sed = search and replace in txt files (nano files)

find out what the "-i" is for in the 
The above 


### Reverse Proxy

1) Find the nginx folder 
    - `/etc/nginx/sites-available/default`

2) Create a backup for the "default" file.
    - `sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default`

3) Nano into the default file 
    - `sudo nano default`

4) Make the changes under "location"
    - change **try_files $uri $uri/ =404;** to **proxy_pass http://localhost:3000;** (in this particualr app.)

5) Save and exit nano txt file.
   1) ctrl+s
   2) ctrl+x

6) Restart nginx to update changes made
    - `sudo systemctl restart nginx`  

7) Check nginx status 
    - `sudo systemctl status nginx`
    - Confirm nginx is active and running


Note: 502 Bad Gateway = app not running but reverse proxy has been set.


Note: Automate reverse proxy using sed command
- `sudo sed -i '/location \/ {/a \        proxy_pass http://localhost:3000;' /etc/nginx/sites-available/default`
- `-i`: edits the file in place.
- `/location \/ {/`: finds the line that starts the location / block.
- `a \ ...`: appends the proxy_pass line after it.
- Adds the line: `proxy_pass http://localhost:3000;` with proper indentation.



Adds the line: proxy_pass http://localhost:3000; with proper indentation.

Note: the app requires nginx to connect to the database. 
The database doesn't. Therefore, the **reverse proxy need to be run in the app script.** 


Note: Configure reverse proxy after installing nginx
 
# Scripting 

- Create the script file by using the nano command to open a txt file and give it a `.sh` extenstion.
    - e.g. `nano prov-app.sh`
    - nano file-name .sh

- Make sure you have manually tested the commands work and they are impodent 

Note: When using a bash script, always commence with `#!/bin/bash` as the very first line at the top.


Command to run a bash script `bash <filename>`

# User Data

Paste in user data in aws.

- User data is design to paste in a script.
- This is done so you don't need log into a vm to run the script.

- When making VM, go to "Advanced" setting, paste the appropriate Bash script into "user data" box
- Avoid modifying your script after pasting into user data. Why? Human Error
- As with any Bash script, it must start with the she-bang line
- It runs as root user
- It only runs once (immediately after VM creation)

As soon as the vm boots up it'll run the script.

Because the user data is run from the home directory, it is important to specify the correct path file where the git clone ends up so the user data script can navigate into it.


Troubleshooting user data script
- view log files 
-sudo nano /var/log/cloud-init-output.log


sudo cannot access the environment variable. 
Do not use sudo to do an npm start/ pm2 start app.js


# Levels of automation for deploying VMs 

Higher level of automation 

Slowest way to run app 

Lower levels of automation

1) Manual Deployment 
	- SSH into instance 
2) Develop Bash Script 
	- SSH into instance to do this 
3) User Data 
	_ SSH into instance not required 
4) Image (AMI) Amazon Machine Image 
	- SSH not required 

Higher Levels of automation 

An Image will include an:
	- OS
	- Installed Software 
	- Any other data

You can use AMI's to create other virtual machines

With the app, nodejs cannot be enabled because it's not a system 
Write a small script to cd into the app folder (after git clone) set up an environment variable if you need it and run the app pm2 start app.js

Use user data to run the above script


# Creating an AMI

## Creating AMI for Database 

1)  Go to the database vm > actions > image and templates > create image 

2) Image name: tech508-nigel-test-sparta-app-ready-to-run-database
	- Add the name in the "image description" + 22.04 Lts mongo db 7 installed 
	- Add a new tag: Same as name of image 
	- Key "Name"


3) Create Image 
   - originl vm's will shut down to create the images.

4) Launch instance using AMI
## Repeat the process for the app vm 

Once the AMI is complete you can delete the original vm's

### run-app-only.sh

1) Add in the User Data a small script to get the app AMI running. 
    - `#!/bin/bash`
    - `export DB_HOST=Private IPV4:27017` 
    - `npm install` (you can comment this out as this would seed the database again. OR you can use to check the database connection)
    - `pm2 kill`
    - `pm2 start app.js`

2) The previous step may or may not work, if it doesn't do the following:
    1) SSH into the new instance created by the the AMI
        - Make sure to change the user from *root* to *ubuntu*
          - e.g. swap this: ssh -i "tech508-nigel-aws.pem" **root**@ec2-54-195-137-53.eu-west-1.compute.amazonaws.com
          - To this: ssh -i "tech508-nigel-aws.pem"**ubuntu**@ec2-54-195-137-53.eu-west-1.compute.amazonaws.com
3) Then do the following 
    - `cd repo/app` =cd to the path of the app
    - `pm2 kill` - in case there any processes using port 3000
    - `pm2 start app.js` - run application 

# AWS auto scaling groups 

## Vertical scaling 

- This scales up the virtual machine 
- e.g vm with 2vcpu and 1GB ram can be verticly scaled to a vm with 4vcpu and 4GB of memory. 
- It can be scaled vertically up or down
- You change the size of the vm
- AWS helps migrate the data from one vm to another and closes the previous one. 



## Horizontal scaling 

- If a vm is unable to handle a load, it will create another vm with the same details. 
- It will create as many vm's as it needs to sustain the load. 
- Scale out = more machines 
- Scale in = less machines. 

AWS uses horizontal auto scaling.  



## How to deploy the Sparta app with High availability and Scaling using an AWS Auto Scaling Group 

- Get the app running > produce an AMI > Launch Template (information to launch the app vm correctly)/ (little user data) > Auto scaling group uses the launch template to create new virtual machines

- Use different availability zones to reduce single point of failure = High availability

Scaling policy: 
example:
- cpu 50% - average across all cpu's
- minimum 2 vm's
- desired 2 vm's
- max 3 vm's

A Load Balancer will distribute the traffic between the virtual machines.
Internet traffic (http/https) goes through the load balancer and is distributed to the vm's.

(Add a name tag Launch Template)

Check auto scaling is working by getting to the app page using the load balancer (DNS)

Deleting auto scaling group does not delete the load balancer and target groups
They must all be deleted seperately


## Create a Launch Template

- Launch Template is found under instances 
1) Create Launch Template 
2) Name: Standard naming convention
   - e.g. tech508-nigel-for-asg-app-lt
   - asg = auto scaling group
3) Under "Application and OS Images (Amzazon Machine Image)
   - Select "My AMIs"
   - Owned by me 
   - Search and select your AMI (make sure it works)
   - Instance type: t3 micro same as instance
   - Key pair login select yours
   - Security group - select one you used for the app
   - In Advanced Details - Update User Data 
     - `#!/bin/bash` 
     - `cd repo/app`
     - `pm2 start app.js`
   - Create Launch Template



# VPC

## What is a VPC

Analogy: AWS is a big apartment building. Default VPC is a shared apartment in the building. The subnets inside the VPC are like rooms in an apartment. A custom VPC is a personal apartment within the building where you're in control of everything in your apartment, security wise. It's about what permissions people have to access your rooms.

- VPC = Virtual Private Cloud
- On Azure this is a Virtual Network 
- AWS is like a building (cloud) 
- The public cloud (AWS) is shared by everyone 
- We have a default VPC 
	- Which has three subnets:
		-1a, 1b, 1c
	- They are the default subnets in the VPC 
	- Each subnet is linked to a particular availability zone.
- Every region has a default VPC. 
- Azure requires you to set up a VPC from scratch 
- Everybody has access to default VPC's in AWS.
- Which is why you can set up a custom VPC.

## Custom VPC 
- You can set parameter of the subnets.
- You can decide whether subnets in a custom VPC are private or public.

Example: 
- Two subnets
	- One subnet in zone 1a > public > for the sparta test app 
	- One subnet in zone 1b > private > for the mongodb (database)


# Architecture for custom VPC to deploy Sparta app with better database security (Diagram)

- VPC CIDR Block - 10.0.0.0/16
	- A block/(neighbourhood) of IP addresses assigned to the 
- All the IP addresses which will be allocated will all be private IP addresses
- First subnet is the public one 
	- It will give it it's own IP address (10.0.2.0/24)
	- The app will go in here 
	- Network security group controls flow of traffic in and out
		- Personal firewall
- The second subnet will be the private subnet 
	- It will also have it's own private IP address (10.0.3.0/24)
	- The database will go in here 
	- Network security group controls flow of traffic in and out
		- Personal firewall


- The way into the app will by via the apps public IP address. 
- However a custom VPC will not allow traffic to make it to the app. 
- You have to set up routes to the app 
- An internet gateway is the way into your VPC
- An internet gateway uses a router
	- You must set up a **route table** to route traffic to the app vm
	- A public route table routes information from the public
- VPC's have a default route table. 
- The default route table routes internal traffic in the VPC 
	- This will allow the app to communicate with the database 


# Create a custom VPC

1) Create the custom VPC
2) Create the subnets 
3) Set up Internet Gateway
4) Set up Public Router Table
5) Add database in private subnet 
6) Add app in public subnet 
	

Note: Internet gateway before route table to reference info from internet gateway.

## Custom VPC step by step:

1) Go to VPC on AWS
 
2) Create VPC
 
3) VPC ONLY
 
4) Name tag: tech508-nigel-2tier-first-vpc
 
5) IPv4 CIDR: 10.0.0.0/16

**vpc is done now we are doing subnets**

6) click subnets on left
 
7) create subnet
 
8) VPC ID: enter your vpc name
 
9) Subnet name: tech508-nigel-public-subnet

10) **Availability Zone:**
    - Europe (Ireland) / euw1-az3 (eu-west-1a)

11) **IPv4 subnet CIDR block**
    - 10.0.2.0/24

12) Add subnet 

13) Repeat with the following changes:
    - Subnet name: tech508-nigel-private-subnet
    - Availability Zone: Europe (Ireland) / euw1-az3 (eu-west-1b)
    - IPv4 subnet CIDR block: 10.0.0.0/16
    - IPv4 subnet CIDR block:10.0.3.0/24

**we are now creating internet gateway**

15) On the left click internet gateways
 
16) click create internet gateway
 
17) Name tag: tech508-nigel-2tier-first-vpc-ig

18) click create internet gateway
 
19) Click attach to a VPC
 
20) select your vpc
 
21) attach internet gateway
 
22) click on the left side: route tables
 
23) click create route table
 
24) name tag: tech508-nigel-2tier-first-vpc-public-rt

25) select your VPC
 
26) Click create route table

**Now we need associate our route a specific subnet**

27) Click actions > edit subnet associations
 
28) select public and save
 
29) click edit routes
 
30) click add route
 
31) Destination 0.0.0.0/0
 
32) Target: internet gateway 
 
33) select that field igw again and select first option on drop down
 
34) save

35) find your ami from instances
 
36) select your database one and launch and call it ...
 
37) Edit security 
 
38) select your vpc
 
39) select create new security group as your last one is on your default settings
 
40) call it same for description: tech508-nigel-2tier-sparta-app-database-sg-allow-27017

41) delete all default group rules and add the following:

tech508-nigel-in-2tier-vpc-sparta-app-db

42) Launch


## Creating a Dashboard

We create a dashboard to recieve statistics regarding our virtual machine i.e. cpu etc. 

Note AWS charges to use dashboard moniting. Azure doesn't charge, it comes as a standard.

1) Launch an Instance 
2) In the instance page 
   1) Select the "Monitoring" tab
   2) Select Managed detailed monitoring 
   3) Enable 
   4) Confrim
  - It lets you know at this point additional charges will apply

3) In the kabob below "Manged detailed monitoring and beside "Explore related"
   - Select "Add to dashboard"
4) Create new 
   1) Name the dashboard 
   2) Select create 
   3) Select "Add to dashboard"

5) The dashboard displays different statistics, but we are focusing on cpu. 
    - You cn select and enlarge the cpu statistics. 
    - You can edit how often you wish te see up dates down to one second. 
    - It is advised to change the time zone to local. 

6) Stressing the cpu
   - We used the finonacci stress test: 
     - <ip>/fibonacci/<interger> (in the browser)
  - We used commands to get the cpu to spike 
    - sudo apt-get install apache2-utils
    - ab -n 1000 -c 100 http://<app VM's IP address>/
    - ab -n 10000 -c 200 http://<app VM's IP address>/

Editing readme 
