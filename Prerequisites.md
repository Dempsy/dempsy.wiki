# Prerequisites

You will need Java 1.6 or higher.

To build an application against Dempsy you will need to add the Dempsy dependencies to your build. This should be as simple as including the following dependency in your maven ```pom.xml``` file (or the gradle equivalent).

```xml
<dependency>
   <groupId>net.dempsy</groupId>
   <artifactId>lib-dempsyspring</artifactId>
   <version>0.7.9</version> <!-- Current version -->
</dependency>
```

The core Dempsy jar files are deployed to the Maven Central Repository. See the section on [Understanding the Dempsy Codebase](Codebase) for a description of each of the artifacts.

You can build Dempsy applications and run them within a single VM. Once you want to run your application distributed you will need an installation of [Apache ZooKeeper](http://zookeeper.apache.org/). In a development environment, or if you are just trying out Dempsy, then you can get away with a single ZooKeeper server but we suggest following the recommendations of the ZooKeeper team.

Also, there is an optional 0mq transport. If you choose to use it you will need to install [0mq](http://www.zeromq.org/). 

Next section: [Simple Example](Simple-Example)
