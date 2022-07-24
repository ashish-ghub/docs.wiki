
## Elastic Network Interfaces (ENI) : 

 https://aws.amazon.com/blogs/aws/new-elastic-network-interfaces-in-the-virtual-private-cloud/



## Elastic-ip :
https://aws.amazon.com/premiumsupport/knowledge-center/intro-elastic-ip-addresses/
Issue : I want to have a public IP address for my EC2 instance that will persist even if my instance is stopped and restarted. How do I do that?

Resolution
An Elastic IP address is a reserved public IP address that you can assign to any EC2 instance in a particular region, until you choose to release it. To allocate an Elastic IP address to your account in a particular region, see Allocating an Elastic IP Address.

When you associate an Elastic IP address with an EC2 instance, it replaces the default public IP address. If an external hostname was allocated to the instance from your launch settings, it will also replace this hostname; otherwise, it will create one for the instance. The Elastic IP address remains in place through events that normally cause the address to change, such as stopping or restarting the instance.

Note: This description applies to most AWS accounts, which are EC2-VPC by default. If your account is EC2-Classic, see Elastic IP Address Differences for EC2-Classic and EC2-VPC.

## FAQ:
VPC:
https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html
https://aws.amazon.com/vpc/faqs/

ec2:
https://aws.amazon.com/ec2/faqs/

Storage:
https://aws.amazon.com/products/storage/?hp=tile&so-exp=below

S3(Simple storage Service)
https://aws.amazon.com/s3/?c=s&sec=srv

Server-less:
https://aws.amazon.com/serverless/?hp=tile&tile=solutions

ELB :
https://aws.amazon.com/elasticloadbalancing/faqs/?nc=sn&loc=5
https://docs.aws.amazon.com/elasticloadbalancing/latest

cloudwatch
https://aws.amazon.com/cloudwatch/faqs/


question sets:
----------------

https://free-braindumps.com/amazon/free-aws-certified-solutions-architect-associate-saa-c02-braindumps.html

25 questions:
https://www.whizlabs.com/blog/aws-solutions-architect-associate-exam-questions/

10 questions:
https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Sample-Questions.pdf


-------------
ELB ( elastic load balancer ) 

### ENI Vs ENA Vs EFA

**Elastic Network Interface (ENI)** - essentially just a virtual networking card. Comes default with EC2 instances.
Use Cases:
management network
seperate network and security appliances in your VPC
dual-home instances with workloads/roles on different subnets
create low-budget, high availability solution
Enhanced Networking - uses single root I/O virtualization (SR-IOV) to provide high networking capabilities on supported instance types.
higher bandwidth, higher packets per second, lower inter-instance latencies.
no additional charge, but must be on supported instance types
use where you want good network performance

**Elastic Network Adapter (ENA)** - supports speeds up to 100Gbps
Virtual Function (VF) - Intel 82599 supports speeds up to 10Gbps
If given option choose ENA over VF on exam


**Elastic Fabric Adapter (EFA)** - network device that you can attach to EC2 instance to accelerate High Performance Computing (HPC) and machine learning applications
EFA provides lower latency and higher throughput than TCP transport used in tradtional HPC systems
uses OS-bypass to bypass OS kernal and communicate directly with EFA device
used mainly for machine learning applications
Not supported on windows, only linux


--------------------------------------------------------------------------------------------------------------------------------------------------

##Interesting questions :
1) Question : A Big Data analytics company writes data and log files in Amazon S3 buckets. The company now wants to stream the existing data files as well as any ongoing file updates from Amazon S3 to Amazon Kinesis Data Streams.
As a Solutions Architect, which of the following would you suggest as the fastest possible way of building a solution for this requirement?

Explanation
Correct option:

**1. Leverage AWS Database Migration Service (AWS DMS) as a bridge between Amazon S3 and Amazon Kinesis Data Streams** - You can achieve this by using AWS Database Migration Service (AWS DMS). AWS DMS enables you to seamlessly migrate data from supported sources to relational databases, data warehouses, streaming platforms, and other data stores in AWS cloud.

The given requirement needs the functionality to be implemented in the least possible time. You can use AWS DMS for such data-processing requirements. AWS DMS lets you expand the existing application to stream data from Amazon S3 into Amazon Kinesis Data Streams for real-time analytics without writing and maintaining new code. AWS DMS supports specifying Amazon S3 as the source and streaming services like Kinesis and Amazon Managed Streaming of Kafka (Amazon MSK) as the target. AWS DMS allows migration of full and change data capture (CDC) files to these services. AWS DMS performs this task out of box without any complex configuration or code development. You can also configure an AWS DMS replication instance to scale up or down depending on the workload.

AWS DMS supports Amazon S3 as the source and Kinesis as the target, so data stored in an S3 bucket is streamed to Kinesis. Several consumers, such as AWS Lambda, Amazon Kinesis Data Firehose, Amazon Kinesis Data Analytics, and the Kinesis Consumer Library (KCL), can consume the data concurrently to perform real-time analytics on the dataset. Each AWS service in this architecture can scale independently as needed.

Architecture of the proposed solution:  via - 
https://aws.amazon.com/blogs/big-data/streaming-data-from-amazon-s3-to-amazon-kinesis-data-streams-using-aws-dms/

Incorrect options:

**2. Amazon S3 bucket actions can be directly configured to write data into Amazon Simple Notification Service (SNS). SNS can then be used to send the updates to Amazon Kinesis Data Streams** - 

**_S3 cannot directly write data into SNS, although it can certainly use S3 event notifications to send an event to SNS. Also, SNS cannot directly send messages to Kinesis Data Streams. So this option is incorrect._**

**3. Configure CloudWatch events for the bucket actions on Amazon S3. An AWS Lambda function can then be triggered from the CloudWatch event that will send the necessary data to Amazon Kinesis Data Streams** - You will need to enable a Cloudtrail trail to use object-level actions as a trigger for CloudWatch events. Also, using Lambda functions would require significant custom development to write the data into Kinesis Data Streams, so this option is not the right fit.

**4. Leverage S3 event notification to trigger a Lambda function for the file create event. The Lambda function will then send the necessary data to Amazon Kinesis Data Streams **- Using Lambda functions would require significant custom development to write the data into Kinesis Data Streams, so this option is not the right fit.


------------

2) A file sharing application is used to upload files to an Amazon S3 bucket. Once uploaded, the files are processed to extract metadata, which takes less than 3 seconds. The volume and frequency of the uploads vary from a few files each hour to hundreds of uploads per hour. The company has hired you as an AWS Certified Solutions Architect Associate to design a cost-effective architecture that will meet these requirements.

Which of the following will you recommend?


Explanation
Correct option:

**1. Set up an object-created event notification within the S3 bucket to invoke an AWS Lambda function to process the uploaded files**

You can use the Amazon S3 Event Notifications feature to receive notifications when certain events happen in your S3 bucket. To enable notifications, you must first add a notification configuration that identifies the events you want Amazon S3 to publish and the destinations where you want Amazon S3 to send the notifications.

Currently, Amazon S3 can publish notifications for the following events: New object-created events, Object removal events, Restore object events, Reduced Redundancy Storage (RRS) object lost events, Replication events.

For this use case, we use the New object created event notification to invoke a Lambda function.

Lambda can run custom code in response to Amazon S3 bucket events. When Amazon S3 detects an event of a specific type (for example, an object-created event), it can publish the event to AWS Lambda and invoke your Lambda function.

Incorrect options:

**2. Set up an object-created event notification within the S3 bucket to invoke Amazon Kinesis Data Streams to process the uploaded files **
- Amazon Kinesis Data Streams cannot be directly invoked from the S3 event notifications. Amazon S3 supports the following destinations where it can publish events: Amazon Simple Notification Service (Amazon SNS), Amazon Simple Queue Service (Amazon SQS) queue, AWS Lambda.

** 3. Set up AWS CloudTrail trails to log S3 API calls. Use AWS AppSync to process the uploaded files **
- AppSync enables you to manage and update mobile app data in real-time between devices and the cloud and allows apps to interact with the data on the mobile device when it is offline. Even if you enable AWS CloudTrail trails to log S3 API calls, you cannot integrate AppSync to provide a solution for the given use case.

**4. Trigger an SNS topic via an S3 event notification when any file is uploaded to Amazon S3. Invoke an AWS Lambda function to process the files** 
- As discussed above, SNS, SQS, and AWS Lambda are the only supported destinations for publishing events from S3. So, configuring the Lambda function directly to an S3 event makes more sense than using an SNS topic that will eventually trigger the Lambda function to process the request.

Reference:

https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html

https://aws.amazon.com/blogs/aws/s3-event-notification/