# Application Load Balancer

## Objective
Deploy two EC2 instances behind an ALB. The ALB must handle all incoming traffic. EC2 instances should not be accessible directly from the internet.

## 1. Two EC2 Instances

Launch two EC2 instances in the same VPC
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.Two%20ec2-1.png" /> 

Use different availability zones where possible
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.Two%20ec2-2.png" />


Install a simple web server using user-data
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.Two%20ec2-3.png" />

## 2. Set Up the ALB

Create an ALB in two public subnets
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.alb-0.25.png" />

<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.alb-0.5.png" />

Add HTTP (port 80) listener
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.alb-1.png" />

Create a Target Group
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.alb-2.png" />

Register both EC2 instances
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.alb-3.png" />

## 3. Security Groups

ALB SG: allow HTTP from anywhere
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.alb-sg-1.png" />

EC2 SG: allow HTTP only from the ALB SG
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.alb-sg-2.png" />

Do not allow direct public access to EC2
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/7e696064ea2518e5ac527f500f9984a4fd0f8041/AWS/Screenshots/Ass2.alb-sg-3.png" />


## 4. Testing

Visit the ALB DNS name
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/6552b0fe086402c897e482c1d94afea94e8ff446/AWS/Screenshots/Ass2.Test1.png" />

Refresh to verify traffic alternates between both instances
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/6552b0fe086402c897e482c1d94afea94e8ff446/AWS/Screenshots/Ass2.Test2.png" />

Confirm health checks are healthy
<img src="https://github.com/pmoh1999/Deveops-Learning/blob/6552b0fe086402c897e482c1d94afea94e8ff446/AWS/Screenshots/Ass2.Test3.png" />
