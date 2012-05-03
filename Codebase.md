## Understanding the Dempsy codebase

Dempsy recognizes three types of developers and the codebase is organized accordingly. 

1)"Application developers" are those that are only concerned with building real-time stream based analytics.

2) However, Dempsy is built on a set of abstractions that allow it to be extended with new transports, routing strategies, monitoring techniques, as well as others. Developers interested in adding new implementations or techniques are "framework developers." 

3) Any developer changing the existing framework or any of the default implementations of the core abstractions are the Dempsy contributors.

The Dempsy codebase is broken into `jar` artifacts that reflect this understanding of the developer community. These artifacts are served from the Maven Central Repository and so should be accessible to any modern build tool (maven, gradle, ivy). The  core codebase is broken into these three layers:

*  The Application Developer Api (lib-dempsyapi). The jar artifact _lib-dempsyapi_ contains all of the annotations, interfaces, exceptions and configuration classes, required for the application developer. To use it your build system should refer to:

```xml
            <groupId>net.dempsy</groupId>
            <artifactId>lib-dempsyapi</artifactId>
```    

* The Dempsy Framework Api (lib-dempsycore). The jar artifact _lib-dempsycore_ contains the the set of core abstractions that Dempsy itself is built on internally. It's meant as an api for those that want to extend the framework itself. For example, if someone doesn't like the current message transport implementations that comes out-of-the-box with Dempsy, they can implement their own and plug it in. This artifact includes `lib-dempsyapi` as a transitive dependency and to use it your build system should refer to:

```xml
            <groupId>net.dempsy</groupId>
            <artifactId>lib-dempsycore</artifactId>
```    
 
* The Default Dempsy Implementation (lib-dempsyimpl). The jar artifact _lib-dempsyimpl_ contains the default implementations for the framework Api (from lib-dempsycore) as well as a set of required concrete classes. This artifact includes `lib-dempsycore` as a transitive dependency and to use it your build system should refer to:

```xml
            <groupId>net.dempsy</groupId>
            <artifactId>lib-dempsyimpl</artifactId>
```    

Dempsy also currently includes two runtime libraries that each support the startup and configuration using a particular Dependency Injection container.

* Spring based startup and configuration (lib-dempsyspring). This library contains the "main" methods for starting Dempsy using Spring. The code here assumes that the `ApplicationDefinition` will be accessible to the Spring application context. This artifact includes `lib-dempsyimpl` as a transitive dependency and to use it your build system should refer to:

```xml
            <groupId>net.dempsy</groupId>
            <artifactId>lib-dempsyspring</artifactId>
```    

* _Note: The Guice support is currently under construction:_ Guice based startup and configuration (lib-dempsyguice). This library contains the "main" methods for starting Dempsy using Google Guice. The code here assumes that the `ApplicationDefinition` will be accessible to the Guice application module. This artifact includes `lib-dempsyimpl` as a transitive dependency and to use it your build system should refer to:

```xml
            <groupId>net.dempsy</groupId>
            <artifactId>lib-dempsyguice</artifactId>
```    


## <a name="appdev"></a> The Application Developer Api

`lib-dempsyapi` contains all of the classes, interfaces, and annotations that an "application developer" would need. Some of those annotation we've seen already. A table with all of the currently available ones follows. Please review the javadocs for more information on each.

<table>
<tr>
<th> Annotation </th><th> Description </th>
</tr>
<tr>
<td> @MessageProcessor </td><td> This is a class annotation that identifies the class of a <em>message processor prototype</em> </td>
</tr>
<tr>
<td> @MessageHandler </td><td> This is a method annotation that identifies a method on a <em>message processor prototype</em> class (which must be annotated with a @MessageProcess annotation) as one that handles a message. The method so annotated must take a single object class which must follow the Dempsy <em>message</em> requirements and can also return a <em>message</em> if desired. </td>
</tr>
<tr>
<td> @MessageKey </td><td> As described above, a Dempsy message class requires that one, and only one, method be annotated as a <em>message key</em>. </td>
</tr>
<tr>
<td> @Activation, @Passivation </td><td> When Dempsy migrates a <em>message processor</em> instance from one <em>node</em> to another, it will first invoke the @Passivation annotated method and then, on another <em>node</em>, after clone-ing the message processor prototype, it will provide the results from the @Passivation to the method annotated with @Activation. In this way Dempsy allows the application to transfer state information. </td>
</tr>
<tr>
<td> @Output </td><td> Dempsy can make calls on <em>message processors</em> based on a particular schedule rather than simply based on incoming data. Methods annotated with the @Output call will be invoked at these scheduled times, and the data they return, if a compliant Dempsy <em>message</em>, will be passed on </td>
</tr>
<tr>
<td> KeySource </td><td> Dempsy can clone <em>message processors</em> during pre-instantiation rather than simply based on incoming data. Based on key space provided by KeySource and current state of the cluster, Dempsy will clone <em>message processors</em>. This process is invoked during start-up of Dempsy node.</td>
</tr>
</table>

# This page is incomplete

Next section: [Non-stream Driven Message Processor Output](Output)