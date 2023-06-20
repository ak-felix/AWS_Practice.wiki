# What is EC2?
* Amazon Elastic Compute Cloud (Amazon EC2) is a web service with which you can run virtual server "instances" in the cloud.
* Amazon EC2 instances can run the Windows, Linux, or MacOS operating systems.
* The EC2 simple web service interface allows you to obtain and configure capacity with minimal friction.
* EC2 is designed to make web-scale cloud computing easier for developers.
* Amazon EC2 changes the economics of computing by allowing you to pay only for capacity that you use.
* Amazon EC2 provides developers the tools to build failure resilient applications and isolate them from common failure scenarios.

***

# Steps to create an EC2 Instance:
* Open AWS Management Console and click the Services Icon.
* Under Services, Click Compute and click "EC2".
![Services](https://github.com/ak-felix/AWS_Practice/blob/main/unknown_001.png)


* Click Launch Instance button in the EC2 Dashboard.
![Dashboard](https://github.com/ak-felix/AWS_Practice/blob/main/unknown_002.png)


* Enter the name of your EC2 Instance.
* Select the AMI which you want to use.
![Name and AMI](https://github.com/ak-felix/AWS_Practice/blob/main/unknown_003.png)


* Now select the Instance type based on your AWS plan.
* Enter the Key pair name if you want to connect to the instance securely
* Scroll down and you will be able to see the VPC available for the EC2 Instance.
* Create Security group and allow SSH traffic to anywhere.
![VPC](https://github.com/ak-felix/AWS_Practice/blob/main/unknown_004.png)


* Then configure the Storage you want for EC2 Instance.
* If you want to enter any Advanced details, click the Advanced details option and enter the details including User data.
![UserData](https://github.com/ak-felix/AWS_Practice/blob/main/unknown_005.png)


* Once you enter all the details and Enter the number of Instances in the right hand side and Click on Launch Instance.
* Then Download the key pair in .pem format.
* Wait sometime for the instance to be in running state.
![Running](https://github.com/ak-felix/AWS_Practice/blob/main/unknown_006.png)

***
# Connect the EC2 Instance using Linux Operating System:
* Navigate to the folder which you download the Key pair.
* Then give required permissions to the keypair.
```bash
$ chmod 600 mykeypair.pem
```
* Once you give permission to the keypair use SSH client to connect to the Instance.Don't forget to replace your EC2 Instance public IPv4 address.
```bash
$ ssh -i "mykeypair.pem" ec2-user@yourpublicIPV4AddressOfInstance
```
* Now you have connected to the EC2 Instance using SSH.
![SSH](https://github.com/ak-felix/AWS_Practice/blob/main/unknown_007.png)