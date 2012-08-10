## <a name="activation"></a> Activation

As shown in the [Lifecycle diagram](The-Message-Processor-Lifecycle) a _message processor_ can be created for one of two reasons: when a message comes in for a message processor that hasn't been created yet, or when the _message processor_ is configured to be [pre-instantiated](Pre-instantiation). In either of these cases it will be cloned from the _prototype_ and any method annotated with the `@Activation` annotation will be invoked. 

There are several reasons you might want to use the `@Activation` annotation:

#### Obtaining the _message key_

The simplest reason is that the _message processor_ can be provided the _message key_ during `@Activation`.  Recall our [WordCount example](Simple-Example). Let's suppose that the `WordCount` _message processor_ needed the _word_ that it was keeping the count for. This might be the case if it needed to emit a subsequent message with the count and its text, for processing further downstream (see the example in the section on [Non-stream Driven Message Processor Output](Output)). In that case the message handler would need to look something like this:

```java
  String wordKey = null;

  @MessageHandler
  public void countWord(Word word)
  {
     if (wordKey == null)
     {
         wordKey = word.getWordText();
     }

     count++;
  }
```

This need is more often the case than not. Notice that annoying piece of boilerplate code (the `if` clause) that will appear in every _message processor_ that needs to know its _key_. This code will execute every time the _message processor_ receives a message, even though it only serves a purpose the first time it's used.

Instead, if the method annotated with `@Activation` takes the key, then the container will invoke that method immediately after the message processor is instantiated, and pass it the key. The following is the alternative:

```java
  String wordKey = null;

  @Activation
  public void setWordText(String key)
  {
     wordKey = key;
  }

  @MessageHandler
  public void countWord(Word word)
  {
     count++;
  }
```

#### State management

Another reason for implementing an `@Activation` method is state management. For stateful _message processors_ the `@Activation` provides a hook for the _message processor_ to load its state from an external store.

Keep in mind that even though there is a [`@Passivation`](#wiki-passivation) that can be used to write data to an external store, because of node failures you are not guaranteed that a previous `@Passivation` was called even if this _message processor_ was recently receiving messages on another node.

#### Rebalancing due to Elasticity (coming by the end of May)

When a _message processor_ is moved from one node to another due to the need to rebalance load (e.g. when a new node enters the cluster, or an existing node leaves the cluster), then the _message processor_ will be passivated in one node, and activated in the other node.

_Note: this is still under design_: Dempsy will provide a means of serializing state information to be passed between the two nodes by means of the return value of the `@Passivation`, and a respective input parameter on the `@Activation` method.

## <a name="passivation"></a> Passivation

To receive notifications when a _message processor_ is being evicted from the container, you can use the `@Passivation` annotation. Methods annotated with `@Passivation` will be called when:

1. An [eviction policy](Eviction) is defined for the _message processor_ and as a result the container has determined that the _message processor_ needs to be removed.
1. The container is being shut down gracefully which causes the `@Passivation` to be invoked on every _message processor_ currently in the container.
1. As part of transporting a _message processor_ from one node to another during elastic rebalancing due to the addition or removal of a node from the cluster.

Next section: [Non-stream Driven Message Processor Output](Output)
