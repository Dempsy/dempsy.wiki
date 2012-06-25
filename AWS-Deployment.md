### Prerequisites
1. Zookeeper running in AWS.
2. Security Group with Zookeeper port opened.

### AMI Creation
To run Dempsy Applications in AWS infrastructure, you will need access to dempsy executable along with application artifacts. If these are accessible from AWS infrastructure, cloudInit could be used to download and install application on any instances created. Other approach is to create an custom AMI with Dempsy and Application installed. 

To create an Custom AMI, start instance with default Amazon AMI.
* Install dempsy by unzip the compressed file or using the rpm (example directory /rel-code/tools/dempsy).
* Install application jar files (example directory /rel-code/apps/).
* Copy or install any other resources/files the application might need.
* Update the zookeeper connect string in the configuration (dempsy.conf) and test the install by starting application `run.sh -a Application -c Cluster -d /rel-code/apps/`
* If successful update the zookeeper connect string to 'PLACEHOLDER'
* Stop the Instance. DO NOT TERMINATE THE INSTANCE.
* Using AWS EC2 console, create and Custom AMI.

For more information on Custom AMI creation please refer AWS Documentation.


This document explains use of custom AMI, starting the applications using cloudInit and scaling with cloudformation scripts.

### CloudInit
CloudInit uses user data associated with an instance for instructions to execute on startup. ready