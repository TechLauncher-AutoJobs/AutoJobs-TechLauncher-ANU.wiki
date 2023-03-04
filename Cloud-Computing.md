

# Topic Overview
## On Premise vs Cloud Computing
### on premise 
- higher pay, less scalability
- a lot huge space for physical servers 
- poor data security ??? (not necessirily)
- appoint a team for hardware and software maintenance
### cloud computing 
- pay for what you use (flexible is the key)
- no server space required 
- no expertise required for hardware and software maintenance 
- better data security 


## Categories for cloud computing 
### Development models 
- public cloud (you don't have a com[complete server)
	](#)- hybrid cloud 
- private 
### Server model
- *IAAS* (interface)
- *PAAS* (Platform)
-  (Software)
### Supplementary 
- [On-Premise vs IAAS vs PAAS vs SAAS ](https://cln.sh/QjY2yVqkmk0xqlJ49N05)



## Cloud Computing ServiceProvider 
### ★ Ones we may choose 
- *AWS* 	             (1st largest)
	- Microsoft Azure    (2nd largest)
	- Digital Ocean      (3rd largest)
### Ones that are extremely old, *but have made great achievements in the past *
IBM Cloud 
VMWare 
google cloud platform 



# Reason for choosing AWS 
 (Amazon Web Services)
- It is a cloud service provider from Amazon, which provers service over the internet (with comparison to the on-site service type of companies)
- Offering all of the three service model "I/P/S as a service" 
- AWS service can be used to create and deploy any type of applications in the cloud

# AWS Life Cycle
- define the **purpose**: 
	- Understand the *requirements* of the business 
	- and determine *what type of applications* to run on the cloud
- define the **hardware**: 
	- Choose a compute service that *will provide the right support* where you resize the* compute capacity* in the cloud to run application programs
		(AWS: *EC2* , Lambda , Elastic Container Service)
- define the **storage**: 
	- Choose a storage service where you can *backup *and *archive* your data over the internet
		(AWS: *S3*, EFS, Glacier)
- define the **network**: 
	- define the network that *securely* delivers data, videos, application etc
	- with* low latency* and* high transfer speed *
		(AWS: VPC, Route 53, Direct Connect)
- ████████████████████████████████████
- ↓ ↓ ↓ the remainder that are not so important for our project at the moment ↓ ↓ ↓
- define the **security **:
	- Set up your security service which enable services for* user authentication* or limiting access to a certain set of users on your AWS resources
	- (AWS: IAM KMS Cognito)
- define **management process and tools**
	- you can have omcplte comer one your cloud environment bydefineing management tools which monitor AWS resources and the customer application running on the AWS platform 
	- (AWS: CloudWatch Auto scaling CloudFormation)
- **testing and process**
	- verify the process using AWS developer tools where you can build test, and develop your code qulaity
	- (AWS: CodeStar CodeBuild CodePipeline)
- **analytics** 
	- Finally, analyze and visualize data by using analytics services where you can start querying data instantly and get results
		Athena EMR CloudSearch
-  ████████████████████████████████████


# Hands on experience with S2 + Ec2

## Requirement 
thought process you might go through such conversation
(to nail down the bunch of AWS service you need) 
1. I have an application which takes a lot of *storage* and works only in the *Linux* system
2. Replies
	You can store all your data in AWS S3
	And you can launch a Linux instance using AWS EC2
3. What is  AWS S3 EC2
4. Replies 
	See the graph [https://cln.sh/Mt3nNjDfrWqNDR2wVRt7](https://cln.sh/Mt3nNjDfrWqNDR2wVRt7)
	AWS EC2 
	is a web service that provides a security and reusable compute capacity in the cloud 
	it can bused to launch has many virtual servers you need  (*processing* unit in the pipeline 
	AWS S3 
	is a simple storage service provided by AWS 
	using S3 you can store and retrieve any amount of data at any time 
	(data *storage* unit in the pipeline )

## Visualisation of the above required pipeline 
[https://cln.sh/t89D08PM3pnqf5TZG4x8](https://cln.sh/t89D08PM3pnqf5TZG4x8)

## Note about using AWS S3* + EC2 
How to turn on the ACL 
![](2023.03.04-Saturday-05PM-003624-Google%20Chrome.jpg)
[https://cln.sh/5LGjZpKZyG1bS1jvSb9x](https://cln.sh/5LGjZpKZyG1bS1jvSb9x)
How to turn off the "Block public access (bucket settings)"
![](DraggedImage.png)
[https://cln.sh/jlh8hG3Flx0F1YbP4lfV](https://cln.sh/jlh8hG3Flx0F1YbP4lfV)
Completed AWS S3 `index.html` demo
[https://cln.sh/QyHjfV9jdwWXWb0vllKD](https://cln.sh/QyHjfV9jdwWXWb0vllKD)
[https://cln.sh/6klT2YC9qPXLjJqfNYZd](https://cln.sh/6klT2YC9qPXLjJqfNYZd)
Completed AWS S3 `URL` / admin page
[https://20230304054931.s3.ap-southeast-2.amazonaws.com/index.html](https://20230304054931.s3.ap-southeast-2.amazonaws.com/index.html)
[https://cln.sh/lCQWKYfzyrP2CnGdDS8M](https://cln.sh/lCQWKYfzyrP2CnGdDS8M)
