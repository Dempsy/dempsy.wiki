### Prerequisites
1. Zookeeper running in AWS.
2. Security Group with Zookeeper port opened.

### AMI Creation
To run Dempsy Applications in AWS infrastructure, you will need access to dempsy executable along with application artifacts. If these are accessible in public repositories, cloudInit can be used to download and install application on any instance created. Other approach is to create an custom AMI with Dempsy and Application installed. 
Follow AWS documentation for AMI creation.

This document explains use of custom AMI, starting the applications using cloudInit and scaling with cloudformation scripts.

### CloudInit
CloudInit uses user data associated with an instance for instructions to execute on startup. ready