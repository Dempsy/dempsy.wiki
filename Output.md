## Non-stream Driven Message Processor Output

As mentioned in the [Message Processor Lifecycle](The-Message-Processor-Lifecycle#wiki-output) section, it is possible to schedule calls on the `MessageProcessor` instances so that they don't have to be completely message driven. We do this by marking which methods are to be called using the `@Output` annotation. The schedule for @Output calls is configurable as part of the `ClusterDefinition`. 

<table border="1"><tr><td>
Note: The @Output scheduler is currently supported but will be changed in the future to be "cron"' like rather than using relative time intervals.
</td></tr></table>


 This is best illustrated by way of expanding the [Simple Example](Simple-Example) from a previous section. Suppose, in our example, we wanted to periodically output the word counts. We would add the method:

```java
...

  @Output
  public void outputResults(Word word)
  {
     System.out.println(myWord.getWordText() + ":" + count);
  }

  ...
```

The above example assumes we've saved off the `Word` message that was first passed to us in the variable `myword`. Now we need to actually schedule the output. This is done in the application configuration. For example, the above Spring based application definition would be extended as so:

```xml
...
       <bean class="com.nokia.dempsy.config.ClusterDefinition">
          <constructor-arg value="mp"/>
          <property name="messageProcessorPrototype">
            <bean class="com.nokia.dempsy.example.userguide.wordcount.WordCount"/>
          </property>
          <property name="outputSchedule">
             <bean class="com.nokia.dempsy.config.OutputSchedule">
               <constructor-arg name="interval" value="60"/>
               <constructor-arg name="timeUnit">
                  <bean class="java.util.concurrent.TimeUnit" factory-method="valueOf">
                      <constructor-arg value="SECONDS"/>
                  </bean>
               </constructor-arg>
             </bean>
          </property>
       </bean>
...
```

Notice the _cluster definition_ for the `MessageProcessor` `WordCount` now contains an `outputShedule` that will cause every `WordCount` `MessageProcessor` instance to have the method `WordCount.outputResults()` method to be called. In the example it simply writes to the standard output the word and it's count to that point.

### _The Processing Pipeline_

Up to now, in this example, the pipeline is two stages. But the first stage (the `Adaptor`) only provides the data. There's only one stage of processing. Dempsy is meant to be used in a pipeline of _message processor clusters_. Let's extend our example to another stage in the processing pipeline. What if we want to rank words we're counting based on usage? We will define a new _message processor prototype_ that receives `CountedWords` and keeps the top 10.

Dempsy will forward any response to a `MessageHandler` or `Output` invocation. So first we must update the existing _output_ method on the _message processor_ as so:

```java
  @Output
  public CountedWord outputResults()
  {
     return new CountedWord(myword,count);
  }
```

Now when output is invoked the `CountedWord` will be returned rather than simply printed out. Dempsy will forward that message on as long as it's a valid Dempsy message (again, a valid dempsy message is one that is `Serializable` and has a means of getting a valid _message key_ using a method annotated with `@MessageKey`). For this example we could have:

```java
public class CountedWord implements Serializable
{
   private static final long serialVersionUID = 1L;

   private long count;
   private String wordText;

   public CountedWord(Word message, long count)
   {
      wordText = message.getWordText();
      this.count = count;
   }

   public long getCount() { return count; }

   public String getWordText() { return wordText; }

   @MessageKey
   public Integer getKey() { return 1; }

   public String toString() { return wordText + ":" + count; }
}
```

A few things to notice. First, the `MessageKey` is always the same. The _message_ design is part of the application and in this case the next stage of _message processors_ will include only a single instance, by design. This will be the case since there is only a single _message key_ ever created from a `CountedWord` message - an Integer with the value of '1'.

Also note, Dempsy error messages are meant to be extensive. It is the philosophy of the Dempsy creators that error messages should point exactly to the problem. Messages that don't indicate exactly what's wrong are useless for developers. In keeping with that spirit Dempsy will use the `toString` on objects supplied to it in error messages. For those messages to be as clear as possible you really should provide a non-default `toString` implementations for all _messages_, _message processor classes_, and _adaptor implementations_. The above example keeps with that rule-of-thumb.

Now, what will `CountedWords` be routed to? A `WordRank` _message processor_, of course. For example:

```java
@MessageProcessor
public class WordRank implements Cloneable
{
   private Comparator<CountedWord> comparator = new Comparator<CountedWord>()
   {
      @Override
      public int compare(CountedWord o1, CountedWord o2)
      {
         long o1c = o1.getCount();
         long o2c = o2.getCount();
         return o1c < o2c ? -1 : (o1c > o2c ? 1 : 0);
      }
   };

   private TreeSet<CountedWord> topTen = new TreeSet<CountedWord>(comparator);

   @MessageHandler
   public void handleCount(CountedWord countedWord)
   {
      topTen.add(countedWord);

      if (topTen.size() > 100)
         trim();
   }

   @Output
   public void outputResults()
   {
      trim();

      for (Iterator<CountedWord> iter = topTen.descendingIterator(); iter.hasNext();)
      {
         CountedWord cur = iter.next();
         System.out.println(cur.getWordText() + ":" + cur.getCount());
      }
   }

   public Object clone() throws CloneNotSupportedException
   {
      return (WordRank)super.clone();
   }

   private void trim()
   {
      TreeSet<CountedWord> newTopTen = new TreeSet<CountedWord>(comparator);
      Iterator<CountedWord> iter = topTen.descendingIterator();
      for (int i=0; i < 10; i++)
         newTopTen.add(iter.next());
      topTen = newTopTen;
   }

}
```

Important things to note here:

1. The `WordRank` _message processor_ doesn't do any synchronization. There's no concern, for example, that while the `topTen` `TreeMap` is being manipulated in the `outputResults()` method it might change in the `handleCount()` method. Since Dempsy invokes both methods it will not invoke them concurrently.
1. The `handleCount()` method is optimized to run as quickly as possible. If the message processor is busy when another message comes in then the message will be lost so message handling needs to be kept short. In this case we only trim the set periodically. Also note that `outputResults` is also kept short because `@Output` methods will cause message loss if they are busy when messages arrive for the _message handler_.
1. The `WordRank` includes an output so we can periodically view the top ten.

Of course. Our application is now expanded so we need to expand out `ApplicationDefinition` by adding a new `ClusterDefinition`. Again, the order of the `ClusterDefinitions` within the `ApplicationDefinition` doesn't matter.

```xml
...
        <bean class="com.nokia.dempsy.config.ClusterDefinition">
          <constructor-arg value="word-rank"/>
          <property name="messageProcessorPrototype">
            <bean class="com.nokia.dempsy.example.userguide.wordcount.WordRank"/>
          </property>
          <property name="outputSchedule">
            <bean class="com.nokia.dempsy.config.OutputSchedule">
               <constructor-arg name="interval" value="30"/>
               <constructor-arg name="timeUnit">
                  <bean class="java.util.concurrent.TimeUnit" factory-method="valueOf">
                      <constructor-arg value="SECONDS"/>
                  </bean>
               </constructor-arg>
            </bean>
          </property>
...
```

Next section: [Pre-Instantiation](Pre-instantiation)
