## Monitoring

Dempsy monitoring is very flexible, detailed, powerful, and designed to be used in a widely distributed system. Out of the box it supports integration with several different "reporting back ends" including:

1. Full integration with [Gaphite](http://graphite.wikidot.com/)
1. Full integration with [Ganglia](http://ganglia.sourceforge.net/)
1. It can write all metrics to a set of CSV files
1. It can write all metrics to the console

... or any combination of the above. With very little effort you can merge the Dempsy framework metrics with application metrics and piggyback your own application monitoring points onto the same system.

Or, like many of the other core abstractions that Dempsy is built on, you can completely replace the implementation and develop your own monitoring extensions. For more information on this see the section on [Framework Development](Framework-Development) and specifically the section on the [Monitoring Api](Monitoring-Api).

Dempsy's default monitoring is built on the [Yammer Metrics library by Coda Hale](http://metrics.codahale.com/), an incredibly simple, flexible and versatile monitoring abstraction.

### Framework Monitoring Metrics

The following lists all of the framework metrics that are gathered. Depending on the back-end selected, aggregations of individual metrics can also be supplied. For example, when using Graphite you can see, not only the raw message count, but also 1-minute, 5-minute, and 10-minute average message rates, among others. Graphite will also provide very useful duration/timing aggregates including medians, standard-deviations, and various _percentile_ times (99th, 99.9th, etc) which can be really useful in tracking down application problems. These aggregations will not be listed in the following table, but can be inferred depending on the aggregation capabilities of the reporting back end.

Keep in mind, metrics are specific to a particular _cluster_ within a particular _node_. Aggregation is provided by the "reporting back end" functionality.

The metrics are broken into three sets. It's useful to keep this distinction in mind:

1. Receive side metrics are those that track information about message receiving. They deal with monitoring what happens from when a message comes into a _node_ to when it's routed to a _message processor_.
1. Processing metrics are those that track information about the processing of messages, including timing, counts and failures.
1. Send side metrics are those that track information about message sending. They deal with monitoring what happens from when a message is dispatched from an _Adaptor_ or returned from a _message processor_ to when it's sent on to the next step in the processing.

#### Receive side metrics

<table>
<tr>
<th> Metric </th><th> Description </th>
</tr>
<tr>
<td> messages-received </td><td> How many messages were successfully received by this <em>node</em>. Note that in <em>Adaptors</em> this will always be zero.</td>
</tr>
<tr>
<td> bytes-received </td><td> How many bytes were successfully received by this <em>node</em>. Note that in <em>Adaptors</em> this will always be zero.</td>
</tr>
<tr>
<td> messages-discarded</td><td> This metric indicates how many messages were discarded. This metric does <b>not</b> incorporate 'failed' messages (see the entry below) but does include 'collisions' (see the entry below). Dempsy usually discards messages due to load when queues fill up. It will always opt to discard the oldest messages. This metric will always be zero in an <em>Adaptor</em>.</td>
</tr>
<tr>
<td> messages-collisions </td><td> Depending on the transport and how it's configured, Dempsy may discard messages if one shows up for a <em>message processor</em> while it's busy working on something else. Transport defaults will queue messages when collisions happen rather than discard them so this metric will always be zero unless the transport configuration is told to 'fail fast'. See the details on the various Transports for more information. This metric is also incorporated into the 'messages-discarded' described above. This metric will always be zero in an <em>Adaptor</em>.</td>
</tr>
<tr>
<td> messages-pending </td><td> The total number of queued messages waiting to be processed at any given point in time. This metric is dependent on the underlying transport and isn't supported in all cases. If the transport queues incoming messages, then it should be supplied. This metric will always be zero in an <em>Adaptor</em>.</td>
</tr>
</table> 

#### Processing Metrics

<table>
<tr>
<th> Metric </th><th> Description </th>
</tr>
<tr>
<td> messages-dispatched </td><td> This is the total number of messages that have been dispatched to a <em>message processor</em> no matter what the eventual disposition of the processing is. This metric will always be zero in an <em>Adaptor</em>.</td>
</tr>
<tr>
<td> messages-processed</td><td> This metric indicates how many messages were successfully processed by a _message processor_. These include all messages provided to a <em>message processor</em> where the<em>message processor</em>'s @MessageHandler returned without throwing an exception, whether or not it returned a message to be forwarded on. This metric will always be zero in an <em>Adaptor</em>.</td>
</tr>
<tr>
<td> messages-mp-failed </td><td> This metric includes all messages provided to a <em>message processor</em> where the <em>message processor</em>'s @MessageHandler threw and exception. This metric will always be zero in an <em>Adaptor</em>. </td>
</tr>
<tr>
<td> messages-dempsy-failed </td><td> This metric includes all message that failed due to a framework/container error when a message was presented to a <em>message processor</em>. These are extremely rare and will be accompanied by an error in the log detailing the problem. This metric will always be zero in an <em>Adaptor</em>. </td>
</tr>
<tr>
<td> message-processors-created </td><td> The total number of <em>message processors</em> that have been created. This is <b>not</b> the total number of message processor currently in the container but the number that have been created since the <em>container</em> was started. Therefore the number is always increasing even when eviction is enabled or elasticity moves instances. The current total number of live <em>message processor</em> will be 'message-processors-created' - 'message-processors-deleted' metrics (see below for 'message-processors-deleted'). This metric will always be zero in an <em>Adaptor</em>.</td>
</tr>
<tr>
<td> message-processors-deleted </td><td> The total number of <em>message processors</em> that have been @Passivated. There are several reasons that a <em>message processor</em> might be passivated. Please review the section on <a href="Activation#wiki-passivation">Passivation</a> for more information. This metric will always be zero in an <em>Adaptor</em>.
</tr>
<tr>
<td> message-processors </td><td> A snapshot of the total number of <em>message processors</em> currently active in the container. This metric will always be zero in an <em>Adaptor</em>.
</tr>
<tr>
<td> mp-handle-message-duration </td><td> The duration of calls on the <em>message processor's</em> @MessageHandler method. Aggregates of this value can be useful in determining application performance bottlenecks. This metric will always be zero in an <em>Adaptor</em>.
</tr>
<tr>
<td> outputInvoke-duration </td><td> The duration of <a href="Output">@Output</a> passes. See the section on <a href="Output">Non-stream Driven Message Processor Output</a>. Aggregates of this value can be useful in determining application performance bottlenecks in the output processing of the application. This metric will always be zero when the <em>message processor</em> has no @Output method or in an <em>Adaptor</em>.
</tr>
<tr>
<td> evictionInvoke-duration </td><td> The duration of <a href="Eviction">Eviction check</a> passes. See the section on <a href="Eviction">Eviction</a>. This metric will always be zero when the <em>message processor</em> has no @Evictable method or in an <em>Adaptor</em>.
</tr>
<tr>
<td> pre-instantiation-duration </td><td> The duration of the <a href="Pre+instantiation">pre-instantiation</a> pass. This metric will always be zero in an <em>Adaptor</em>.
</tr>
</table> 

#### Send side metrics

<table>
<tr>
<th> Metric </th><th> Description </th>
</tr>
<tr>
<td> messages-sent </td><td> How many messages were successfully sent out of this <em>node</em>. </td>
</tr>
<tr>
<td> bytes-sent </td><td> How many bytes were successfully sent out of this <em>node</em>.</td>
</tr>
<tr>
<td> messages-unsent </td><td> This metric indicates how many messages where an attempt was made to send, but were discarded prior to successfully transmitting the message. This count is <b>not</b> incorporated in the above  'messages-sent' metric since that only covers successfully transmitted messages. There are several reasons this metric can be triggered. They include: 1) There is no current destination available for the message. 2) The message has no @MessageKey or reflection failed to retrieve it. 3) A shutdown happens while the message is being queued. 4) An exception (likely an I/O exception) happens when attempting to transmit the message. 4) There are too many messages queued up to be sent out to a particular destination. In this case Dempsy will always opt to discard the oldest messages.</td>
</tr>
<tr>
<td> messages-out-pending </td><td> The total number of queued messages waiting to be transmitted at any given point in time. This metric is dependent on the underlying transport and isn't supported in all cases. If the transport queues outgoing messages, then it should be supplied.</td>
</tr>
</table> 

### Monitoring Configuration

The monitoring can be tuned in several different ways but each of these require setting the `statsCollectorFactory` property on the [Application Definition](ApplicationDefinition) and setting parameters on the implementation provided. The property is set to an implementation of the interface `com.nokia.dempsy.monitoring.StatsCollectorFactory` (again, see the [Monitoring Api](Monitoring-Api) section for more details on this interface and how to provide your own implementation). The implementation provided with Dempsy is called `com.nokia.dempsy.monitoring.coda.StatsCollectorFactoryCoda` (named after [Coda Hale](http://codahale.com/)).

As an example, one that will be the basis of the following sections, you would add the following to your Application Definition for your application:

```xml
<beans>
  <bean class="com.nokia.dempsy.config.ApplicationDefinition">
    <constructor-arg value="myApplication" />
    ...        
    <property name="statsCollectorFactory">
        <bean class="com.nokia.dempsy.monitoring.coda.StatsCollectorFactoryCoda" />
    </property>
    ...
```

Of course, without any properties set on the `StatsCollectorFactoryCoda` there's nothing more than the default already gives you. The properties that can be set are described in the following sections: 

#### Enabling various monitoring reporting back-ends

By default, Dempsy's monitoring implementation isn't configured with any "reporting back-ends" (see the enumerated list above). However, <b>all metrics are automatically exposed via JMX even if no (other) reporting back ends are configured</b>. If you want to use one of the reporting back-ends you need to supply a list of reporting specs (`com.nokia.dempsy.monitoring.coda.MetricsReporterSpec` instances) to the configuration of the `StatsCollectorFactoryCoda` implementation.

To select different reporting back ends you use the `type` property on the `MetricsReporterSpec`. The following shows how to select Graphite:

```xml
<beans>
  <bean class="com.nokia.dempsy.config.ApplicationDefinition">
    <constructor-arg value="myApplication" />
    ...        
    <property name="statsCollectorFactory">
      <bean class="com.nokia.dempsy.monitoring.coda.StatsCollectorFactoryCoda" >
        <property name="reporters">
          <list>
            <bean class="com.nokia.dempsy.monitoring.coda.MetricsReporterSpec">
              <property name="type">
                <value type="com.nokia.dempsy.monitoring.coda.MetricsReporterType">GRAPHITE</value>
              </property>
    ...
```

`MetricsReporterType` is an enum with the values: `GRAPHITE`,`GANGLIA`,`CONSOLE`,`CSV`.

<table><tr><td> Note: You can enable multiple reporting back ends simultaneously by providing multiple MetricsReporterSpecs in the list for the "reporters" property.</td></tr></table>

<table><tr><td> Note: Keep in mind, all metrics are automatically reported through JMX not matter which, or how many, "reporting back-ends" are enabled.</td></tr></table>

##### Configuring Graphite

Here is an example of how you configure Graphite as the reporting back end for the monitoring:

```xml
<beans>
  <bean class="com.nokia.dempsy.config.ApplicationDefinition">
    <constructor-arg value="myApplication" />
    ...        
    <property name="statsCollectorFactory">
      <bean class="com.nokia.dempsy.monitoring.coda.StatsCollectorFactoryCoda" >
        <property name="reporters">
          <list>
            <bean class="com.nokia.dempsy.monitoring.coda.MetricsReporterSpec">
              <property name="type">
                <value type="com.nokia.dempsy.monitoring.coda.MetricsReporterType">GRAPHITE</value>
              </property>
              <property name="period" value="1"/>
              <property name="unit">
                <value type="java.util.concurrent.TimeUnit">MINUTES</value>
               </property>
               <property name="hostName" value="${graphite.host}"/>
               <property name="portNumber" value="${graphite.port}"/>
            </bean>
          </list>
        </property>
      </bean>
    </property>
    ...
```

When configuring the `StatsCollectorFactoryCoda` to report to Graphite you <b>MUST</b> supply:

1. the: `period` and the `unit`, together these provide the time period for successive outputs to Graphite
1. the `hostName` and `portNumber` for where the Graphite server is listening.

Notice that in the above example, the Spring configuration assumes the `PropertyPlaceholderConfigurer` or `-D` command line parameters are being used to supply the graphite host name and port.

##### Configuring Ganglia

Ganglia configuration is identical to Graphite configuration except the `type` is `GANGLIA`. For example:

```xml
<beans>
  <bean class="com.nokia.dempsy.config.ApplicationDefinition">
    <constructor-arg value="myApplication" />
    ...        
    <property name="statsCollectorFactory">
      <bean class="com.nokia.dempsy.monitoring.coda.StatsCollectorFactoryCoda" >
        <property name="reporters">
          <list>
            <bean class="com.nokia.dempsy.monitoring.coda.MetricsReporterSpec">
              <property name="type">
                <value type="com.nokia.dempsy.monitoring.coda.MetricsReporterType">GANGLIA</value>
              </property>
              <property name="period" value="1"/>
              <property name="unit">
                <value type="java.util.concurrent.TimeUnit">MINUTES</value>
               </property>
               <property name="hostName" value="${ganglia.host}"/>
               <property name="portNumber" value="${ganglia.port}"/>
            </bean>
          </list>
        </property>
      </bean>
    </property>
    ...
```

Again, like for Graphite, you <b>MUST</b> supply:

1. the: `period` and the `unit`, together these provide the time period for successive outputs to Ganglia
1. the `hostName` and `portNumber` for where the Ganglia server (carbon-cache agent) is listening.

##### Configuring CSV output

For CSV output you just need to supply the output directory. The CSV reporter will periodically append data to metric-specific files in that output directory. An example of how to configure it follows:

```xml
<beans>
  <bean class="com.nokia.dempsy.config.ApplicationDefinition">
    <constructor-arg value="myApplication" />
    ...        
    <property name="statsCollectorFactory">
      <bean class="com.nokia.dempsy.monitoring.coda.StatsCollectorFactoryCoda" >
        <property name="reporters">
          <list>
            <bean class="com.nokia.dempsy.monitoring.coda.MetricsReporterSpec">
              <property name="type">
                <value type="com.nokia.dempsy.monitoring.coda.MetricsReporterType">CSV</value>
              </property>
              <property name="period" value="1"/>
              <property name="unit">
                <value type="java.util.concurrent.TimeUnit">MINUTES</value>
               </property>
               <property name="outputDir" >
                 <bean class="java.io.File">
                    <constructor-arg value="${csv.outdir}" />
                 </bean>
               </property>
            </bean>
          </list>
        </property>
      </bean>
    </property>
    ...
```

You <b>MUST</b> supply:

1. the: `period` and the `unit`, together these provide the time period for successive outputs to the individual CSV files.
1. the `outputDir` of where to write the files.

##### Configuring Console output

You can configure Dempsy to periodically report the metrics to the console (stdout):

```xml
<beans>
  <bean class="com.nokia.dempsy.config.ApplicationDefinition">
    <constructor-arg value="myApplication" />
    ...        
    <property name="statsCollectorFactory">
      <bean class="com.nokia.dempsy.monitoring.coda.StatsCollectorFactoryCoda" >
        <property name="reporters">
          <list>
            <bean class="com.nokia.dempsy.monitoring.coda.MetricsReporterSpec">
              <property name="type">
                <value type="com.nokia.dempsy.monitoring.coda.MetricsReporterType">CONSOLE</value>
              </property>
              <property name="period" value="1"/>
              <property name="unit">
                <value type="java.util.concurrent.TimeUnit">MINUTES</value>
               </property>
            </bean>
          </list>
        </property>
      </bean>
    </property>
    ...
```

You <b>MUST</b> supply the: `period` and the `unit`, together these provide the time period for successive outputs to the console.

#### Metric Naming

Metrics are named hierarchically and various reporting back-ends (and JMX) handle these names differently. Metric naming is important for management and aggregation purposes. For example, it helps to be able to separate the 'messages-received' coming from different applications, hosts, or difference deployment environments (development, testing, etc). This is especially important where the metrics are centrally gathered, tracked and managed.

By default, Dempsy provides it's metrics using the following naming scheme:

```
[environment prefix][node name][application name]-[cluster name].Dempsy.[metric name]
```

Note that the _environment prefix_ and the _node_ only apply to the Graphite and Ganglia reporting back-ends and do not effect the names of the monitoring points in either the other back-ends or in JMX.

Keep in mind that some back-ends, like Graphite, give special meaning to the '.' character.

The _environment prefix_ provides a means to prepend an indication as to which environment this node is running in. This allows for the use of a single Graphite or Ganglia server to monitoring multiple environments and yet, at the top of the hierarchy, separate all of the metrics by which environment they're from. 

You supply the environment prefix in one of two ways. First, you can set the `environmentPrefix` property directly on the `StatsCollectorFactoryCoda` instance when configuring it as described above. Alternatively you can provide a system property using `-Denvironment.prefix=...`. The system property will take precedence.

The _environment prefix_ doesn't assume a '.' after it by default so if you want the back-end to acknowledge the environment as a place in the hierarchy of the name, then you should include the '.' when you specify the prefix. For example, in Graphite, there's a difference between `-Denvironment.prefix=test-` and `-Denvironment.prefix=test.`. The latter will allow the collapsing of the hierarchy under the top level environment name, the former will not. This allows the person providing the environment name to determine whether or not they want it flat, or hierarchical.

The _environment prefix_ has no effect on the name within JMX or within reporting back-ends other than Graphite and Ganglia.

The _node name_ is derived from the transport. In most cases it will be the IP Address of the host that the node in question is running on. However, since the IP address has '.' characters in it, this would cause Graphite to create a hierarchy out of the octets of the address so the '.' characters are replaced with '-' characters.

The _node name_ has no effect on the name within JMX or within reporting back-ends other than Graphite and Ganglia.

Next comes the `[application name]-[cluster name]`. This is directly from the Application Definition and Cluster Definition that's driving the _node_ in question. The preference here is to flatten out the metrics (not use the '.'). This is a preference based on experience. If you really don't like this you can overload the naming scheme following the directions in the [Monitoring Api](Monitoring-Api).

In order to separate framework metrics from application metrics, a point in the hierarchy is inserted using `.Dempsy.` which will cause all of the framework metrics to be grouped under a `Dempsy` subset.

Each metric from the tables above will then be the last part of the name. Below this point in the name hierarchy will be the specific aggregates provided by [Yammer Metrics](http://metrics.codahale.com/) and will depend on the type of metric.

#### Providing Application Specific Metrics

Since Dempsy is built on [Yammer Metrics](http://metrics.codahale.com/), then simply using Yammer Metrics directly in your application will expose those metrics through whatever back-ends are configured along with the framework metrics.

Of course, it will help to use a naming scheme within Yammer Metrics that cooperates with the existing Dempsy framework use in order to have all of your metrics organized together with the framework metrics. There is no need to handle the _environment name_ or _node name_ portions of the metric names as those are specific to the reporting back-end and configured through the above configuration techniques. An example follows:

```java
import com.yammer.metrics.core.MetricName;

  ...
     MetricName appMetricName = 
          new MetricName(applicationName + "-" + clusterName,"application", "my-custom-application-metric");
  ...
```

If you want access to the `ClusterId` that you're particular _message processor_ is running in, you can use the [@Start method](The-Message-Processor-Lifecycle#wiki-start) on the _message processor prototype_.


Next section: [Executor Configuration](Executor-Configuration)
