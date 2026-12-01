# AWS-LOAD-BALANCER
# EX 6B AWS LOAD BALANCER
## NAME:SARAVANAN SHAM PRAKASH
## REG NUMBER: 212224230254

## AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

## ALGORITHM
### Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

### Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

### Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

### Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.

### Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.
### Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

## OUTPUT
<img width="1653" height="752" alt="image" src="https://github.com/user-attachments/assets/8b730700-cd99-45e1-bece-d994f1293efe" />
<img width="1648" height="740" alt="image" src="https://github.com/user-attachments/assets/4d219156-3588-404d-91dd-0453a8a69c85" />
<img width="1651" height="733" alt="image" src="https://github.com/user-attachments/assets/3717f44e-3704-4a7c-931e-e7fadfbe54f9" />
<img width="1648" height="738" alt="image" src="https://github.com/user-attachments/assets/f45a3f4b-56e6-4148-899e-fa66e6ea88ff" />
<img width="1651" height="737" alt="image" src="https://github.com/user-attachments/assets/9f2d3aee-0fdd-4881-b228-743b67557290" />
<img width="1647" height="738" alt="image" src="https://github.com/user-attachments/assets/5e5619b6-b237-449c-92be-58e52fb5a7c3" />
<img width="1646" height="782" alt="image" src="https://github.com/user-attachments/assets/180a2654-63d4-40b5-afac-81103e9e65a5" />
<img width="1650" height="731" alt="image" src="https://github.com/user-attachments/assets/4199f9c2-428a-4eb0-98cd-942e053644cd" />
<img width="1647" height="790" alt="image" src="https://github.com/user-attachments/assets/05a33492-9366-4195-b925-c48ede0c21b2" />



## RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.
