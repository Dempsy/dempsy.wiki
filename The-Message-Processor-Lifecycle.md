#The _Message Processor_ Lifecycle

The core of a Dempsy application is the Message Processor. All of the features of Dempsy can be understood by walking through the lifecycle of a message processor. The following diagram is the reference for the rest of the section which will walk through each phase and transition.

<div align="center">
<table align="center" width="70%" border="1" >
<tr><td>
<img width="100%" src="https://raw.github.com/wiki/Dempsy/Dempsy/images/MPLifecycle.png" alt="Message Processor Lifecycle" />
</td>
</tr>
<tr><td><center>Fig. 1 Message Processor Lifecycle</center></td></tr>
</table>
</div>

##### <a name="construct"></a> Construct
First, the _message processor prototype_ is instantiated (constructed) on start-up of the node. You therefore have access to all of the DI framework capabilities for configuring your prototype.

In the diagram the lifecycle stages of the _message processor prototype_ (as opposed to the _message processor_) are the four stages in the top center of the diagram.

Keep in mind the distinction between a _message processor prototype_ and a _message processor_. There is a reason this is called a _prototype_. The instance that's instantiated on start-up by the dependency injection framework serves as a template for future instances. Dempsy will use the "`clone`" method to create more instances from this prototype. You need to consider that when you configure and initialize your _message processor prototype_ and when you write the "`clone`" method.

Also note, there will be a prototype created within each _node_ that the specific _message processor_ will be running in. However, it is possible that instances within one _node_ were instantiated from cloning a prototype within another node and then that instance was migrated as part of Dempsy's elastic behavior. This could affect you if you rely on static members in your classes or on references between _message processors_ and the _message processor prototype_.

##### <a name="start"></a> @Start (this functionality may not survive to 1.0)

Currently, all _prototypes_ are instantiated in every node even if they aren't used. Therefore Dempsy provides an opportunity to initialize the prototype in a phase of the lifecycle other than construction that will only be invoked in _nodes_ where the prototype will be used. Any method annotated with @Start will be called after construction. You can think of this as a @PostContruct for the _prototype_. 

<table border="1"><tr><td>
Note: we intend to introduce "lazy construction" of <em>message processor prototypes</em> which will remove the need for the @Start annotation and lifecycle phase of the <em>prototype</em>. To keep up with the progress and decisions on this issue, or participate in the discussion, see the "<a href="https://github.com/Dempsy/Dempsy/issues/4">Lazy instantiation of Mp Prototypes</a>" issue.
</td></tr></table>

##### <a name="prototypeready"></a> Prototype Ready

After the @Start, or after the Construction if there is no method annotated with an @Start, the _message processor prototype_ enters the Prototype Ready phase where it will now serve as a template to create _message processors_ as needed.

##### <a name="clone"></a> clone()

From the Prototype Ready state, the "clone()" method can be invoked for one of two reasons.

1. When a message comes into the node for with a key for a _message processor_ that has not yet been created, then ```clone()``` will be invoked on the prototype.
1. There is a means of [pre-instantiating](Pre-instantiation) the entire _key space_ in a cluster. Please see the section on [pre instantiation of message processors](Pre-instantiation).

##### <a name="activate"></a> [@Activation](Activation)

The _message processor_ resulting from the ```clone``` method call is then _activated_ by having any method annotated with the @Activation annotation invoked. If the @Activation method takes a parameter of the type of the _message key_ then the key is passed to the @Activation method.

@Activation annotated method is called during [pre-instantiation](Pre-instantiation) process on each Message Processor clone.

While not shown on this diagram, @Activation will also be called when a prototype is migrated from one node to another. See the section on [elasticity] and to corresponding diagram.

See the section on [Activation and Passivation](Activation) for more details.

##### <a name="ready"></a> Ready

In this state the _message processor_ is available to be used in normal processing. It can now be used to handle messages, @Output directives (see below), or @Evictable checks (see below). If the _message processor_ was  created in response to an incoming message, it will immediately be given the message to work on and enter the @MessageHandler phase.

##### <a name="messagehandler"></a> @MessageHandler

When a message comes in for the _message processor_ then the appropriate method annotated with the @MessageHandler annotation will be invoked and given the message. Any resulting data will be routed on to any _cluster_ capable of receiving the message.

##### <a name="output"></a> [@Output](Output)

Dempsy will periodically invoke any method on a _message processor_ that's annotated with the @Output annotation. The schedule for @Output calls is configurable as part of the `ClusterDefinition`. 

@Output provides a mechanism for message processors to add data to the Dempsy processing chain without it being driven from the stream itself. Any messages returned from the invocation of the _message processor_ @Output method will be routed on to any clusters that handle those messages.

<table border="1"><tr><td>
Note: The @Output scheduler is currently supported but will be changed in the future to be "cron"' like rather than using relative time intervals. You can keep up with this development or comment on it by watching the enhancement issue "<a href="https://github.com/Dempsy/Dempsy/issues/10">Cron-like output scheduler</a>."
</td></tr></table>

See the section on [Non-stream Driven Message Processor Output](Output) for more details.

##### <a name="evictable"></a> @Evictable 

<table border="1"><tr><td>
Note: This is currently being implemented, see the "<a href="https://github.com/Dempsy/Dempsy/issues/22">Mp Eviction Policy Implementation</a>" issue to keep track of the progress.
</td></tr></table>

In some use cases, there may be a desire for _message processor_ instances to be transient. For example, in a case where message processors are monitoring events from an individual session with a unique id. Once that session closes the message processor will never be invoked again, but will remain in the container.

For such cases Dempsy provides a means for the _message processor_ to let the container know that it can be evicted from the container. If the _message processor_ annotates a method with the @Evictable annotation that returns a `boolean` then the container will periodically invoke that method. If that method ever returns `true`, an indication that the _message processor_ instance can be removed from the container, then that _message processor_ will never have the message handler or @Output method invoked again, and will eventually be cleaned up by garbage collection.

##### <a name="passivation"></a> [@Passivation](Activation#wiki-passivation)

When a _message processor_ is going to be removed from a container, the message processor is notified via any method that is annotated with the @Passivation annotation. This phase of the lifecycle provides the _message processor_ with a clean means of managing its state.

There are two events that will cause a _message processor_ to have the @Passivation method invoked.

1. As described above, the _message processor_ is being evicted from the container.
1. The @Passivation method is called when a _message processor_ is about to be migrated to another node in the cluster.

Keep in mind that in cases where an application has stateful message processors, Dempsy relies on the application to manage that state. While the @Passivation method can be helpful, it cannot be relied upon as the sole point where stateful applications will persist their state information. In the case of node failures @Passivation is not invoked, but the recreation and @Activation of that _message processor_ can still happen on another node following such a failure.

See the section on [Activation and Passivation](Activation) for more details.

Next section: [Activation and Passivation](Activation)
