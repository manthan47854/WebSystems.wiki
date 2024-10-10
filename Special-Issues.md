## Special Issue 1: What Happens When an Instance Stops Running?
***

When an EC2 instance stops, any data stored locally on the instance may be lost unless it is saved as an Amazon Machine Image (AMI). To prevent data loss, follow these steps to create and export an AMI to Amazon S3 for backup:

Steps to Create and Export an AMI:
1.Create an AMI:

* Go to the EC2 console.
* Select the instance you want to back up.
* Click on the Actions dropdown, navigate to Image and templates, and then select Create Image.
* Provide a name and description for the AMI, and click on Create Image.

2.Export the AMI to Amazon S3:

* Once the AMI is created, use the AWS Command Line Interface (CLI) or the EC2 * console to export the AMI to an S3 bucket.
* Ensure you have the appropriate IAM permissions to export AMIs and access S3.

What are the cost involved?
***
* Cost occur for Storing and Exporting AMI
1. Costs based on the size of the AMI stored in Amazon S3 [Click here](https://aws.amazon.com/s3/pricing/)
1. Additional costs may apply for data transfer out of EC2 and for S3 storage.[Click here](https://aws.amazon.com/ec2/pricing/)

## Special Issue 2: IP Address Changes on Reboot
***

EC2 instances receive new public IP addresses each time they are rebooted. This can lead to difficulties in accessing the instance, especially if you have hardcoded the IP address in applications or configurations.

**### Solution: Elastic IPs (EIPs)<br>**
To retain a static IP address for your EC2 instance, use an Elastic IP (EIP). An Elastic IP is a static IPv4 address designed for dynamic cloud computing. It allows you to:

* Associate the Elastic IP with your instance.
* Maintain the same public IP address even after reboots or instance stops.
**Steps to Allocate and Associate an Elastic IP:**
1. Allocate an Elastic IP:

* Go to the EC2 console.
* Click on Elastic IPs in the left sidebar.
* Click on the Allocate Elastic IP address button and confirm.

2. Associate the Elastic IP with your Instance:**

* After allocation, select the Elastic IP, click on Actions, and choose Associate Elastic IP address.
* Select the instance you wish to associate with the EIP and click Associate.

<br><br>
By using an Elastic IP, you ensure that your instance retains a consistent public IP address, making it easier to manage and connect to your services.
