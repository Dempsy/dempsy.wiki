### Prerequisites
1. Zookeeper running in AWS.
2. Security Group with Zookeeper port opened.

### AMI Creation
To run Dempsy Applications in AWS infrastructure, you will need access to dempsy executable along with application artifacts. If these are accessible from AWS infrastructure, cloudInit could be used to download and install application on any instances created. Other approach is to create an custom AMI with Dempsy and Application installed. 

To create an Custom AMI, start instance with default Amazon AMI.
* SSH into the box.
* Install dempsy by unzip the compressed file or using the rpm (example directory /rel-code/tools/dempsy).
* Install application jar files (example directory /rel-code/apps/).
* Copy or install any other resources/files the application might need.
* Update the zookeeper connect string in the configuration (dempsy.conf) and test the install by starting application `run.sh -a Application -c Cluster -d /rel-code/apps/`.
* If successful update the zookeeper connect string to 'PLACEHOLDER'
* Clean all the log & tmp directories.
* Stop the Instance. DO NOT TERMINATE THE INSTANCE.
* Using AWS EC2 console or EC2 tools, create new AMI.

For more information on Custom AMI creation please refer [AWS Documentation](http://docs.amazonwebservices.com/AWSEC2/latest/UserGuide/creating-an-ami.html).

### CloudInit
CloudInit developed by Ubuntu community to initialize the cloud instances uses data associated with an instance for instructions to execute on start-up. This data could be cloudinit commands or unix shell script.

This examples uses script in the user-data to execute commands on start-up. More information on cloudInit can be found at [Ubuntu](https://help.ubuntu.com/community/CloudInit) and [AWS](http://docs.amazonwebservices.com/AWSCloudFormation/latest/UserGuide/cloudformation-waitcondition-article.html)

Following shell script will be used to initialize the cloud instance.

    #!/bin/sh
    sudo yum -y update
    sed -i 's/PLACEHOLDER/$ZkConnectStr/' $DempsyHomeconf/dempsy.conf
    rm $DempsyHomelog/*
    $DempsyHomerun.sh -a $ApplicationName -c $ClusterName -d $AppHome start


This script will 
* Update all the software from yum repositories. 
* Update dempsy.conf for zookeeper connect string by replacing string 'PLACEHOLDER' with value from parameter.
* Clean dempsy log directory.
* Start dempsy application based on parameters passed in.

### Cloud Formation
Cloud Formation template files defined in JSON format enables provisioning of AWS infrastructure deployments  predictably and repeatedly. All the resources defined in one template are group together as a single unit (called stack). Entire stack can be created/initialized together or destroyed together. If one of the resource in the stack fails, entire stack fails and is roll backed.

All input parameters/variables are defined under Key "Parameters"

      "InstanceType" : {
         "Description" : "Type of EC2 instance to launch",
         "Type" : "String",
         "Default" : "t1.micro"
      }
