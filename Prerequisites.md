# Prerequisites

You will need Java 1.6 or higher.

To build an application against Dempsy you will need to add the Dempsy dependencies to your build. This should be as simple as including the following dependency in your maven ```pom.xml``` file (or the gradle equivalent).

```xml
<dependency>
   <groupId>net.dempsy</groupId>
   <artifactId>lib-dempsyapi</artifactId>
   <version>${dempsy.version}</version>
   <scope>provided</scope>
</dependency>
```

The current dempsy version is 0.5 so you will need to also include the pom.xml file property or use it directly in the dependency declaration.  Scope is provided because Dempsy is packaged separately from your application.

We are in the process of adding Dempsy to the central repository but the binaries will also be available packaged in a zip file in the [Downloads section of the GitHub project](https://github.com/Dempsy/Dempsy/downloads).

You can build Dempsy applications and run them within a single VM. Once you want to run your application distributed you will need an installation of [Apache ZooKeeper](http://zookeeper.apache.org/). In a development environment, or if you are just trying out Dempsy, then you can get away with a single ZooKeeper server but we suggest following the recommendations of the ZooKeeper team.

Next section: [Simple Example](Simple-Example)
