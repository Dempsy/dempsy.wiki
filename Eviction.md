##Eviction

### This feature is under construction

<table border="1"><tr><td>
Note: This feature is currently being implemented, see the "<a href="https://github.com/Dempsy/Dempsy/issues/22">Mp Eviction Policy Implementation</a>" issue to keep track of the progress or to comment or make suggestions.
</td></tr></table>

In some use cases, there may be a desire for _message processor_ instances to be transient. For example, in a case where message processors are monitoring events from an individual session with a unique id. Once that session closes the message processor will never be invoked again, but will remain in the container.

For such cases Dempsy provides a means for the _message processor_ to let the container know that it can be evicted from the container. If the _message processor_ annotates a method with the @Evictable annotation that returns a `boolean` then the container will periodically invoke that method. If that method ever returns `true`, an indication that the _message processor_ instance can be removed from the container, then that _message processor_ will never have the message handler or @Output method invoked again, and will eventually be cleaned up by garbage collection.


