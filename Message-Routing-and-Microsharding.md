#Message Routing and Microsharding

As described in the [Simple Example](Simple-Example#wiki-messageprocessoraddressing), Dempsy associates an each unique _@MessageKey_ value with an individual _message processor_ instance. The main job of Dempsy then is to find the correct _message processor_ to deliver each message to, among a cluster of machines. By default, Dempsy does this through the concept of _microsharding_.

Conceptually _microsharding_ is elegant and provides several advantages over other solutions.

* It applies a _constant_ amount of computational resources to the message routing problem, independent of the number of potential or actual _message processors_ (the _message key space_ size) or compute nodes. This is as opposed to tracking the location of each individual _message processor_.
* It provides a uniform distribution of _message processors_ across compute nodes. This is as opposed to algorithms like the "distributed hash table."
* It allows for "stickiness" of _message processor_ node locations when the cluster topology changes. This is as opposed to stateless algorithms like a simple mod operation on the key's hash code over the number of nodes. In this case existing message processors would be reshuffled among the nodes every time a new node entered or left the cluster.

_Microsharding_ is a technique where the _key-space_ for all potential _message processors_ is broken up among a fixed number of _shards_. _Shards_ are assigned uniquely to the currently available compute _nodes_.  The number of _shards_ `M` is `>>` the number of _nodes_ `N`. A shard is uniquely assigned to an individual _node_ while a _node_ will have many _shards_. The relationship between which _nodes_ own which _shards_ is managed by ZooKeeper.

<div align="center">
<table align="center" width="70%" border="1" >
<tr><td>
<img width="100%" src="https://raw.github.com/wiki/Dempsy/Dempsy/images/Dempsy-microsharding.png" alt="Microsharding" />
</td>
</tr>
<tr><td><center>Microsharding</center></td></tr>
</table>
</div>

In order to locate the correct _node_ that a _message processor_ is on, Dempsy will:

1. Get the _@MessageKey_ from the _message_ instance.
1. Get the `hashCode` of the _@MessageKey_
1. Find the _shard_ associated to the _message processor_ to which the message is addressed using `shard = message key's hash code % M`
1. Route the message to the _node_ that owns the computed _shard_.

Using _microsharding_ it's easy to manage changes to the _cluster_ of _nodes_. Suppose a new _node_ enters the _cluster_. An imbalance is introduced where the _shards_ are no longer evenly distributed among the _nodes_. In this case, using ZooKeeper as the intermediary, the new _node_ will negotiate for shards until the number of shards is evenly distributed again.

As a concrete example, let's say there's 5 nodes and 100 shards. That means each _node_ has 20 _shards_. If a 6th _node_ enters the _cluster_ then the most any _node_ should have would be 17 and the least any should have would be 16. The new _node_ has zero and must acquire at least 16. The other _nodes_ all have 20 and need to give up at least 4. In Dempsy's default _RoutingStrategy_ this is done in a completely decentralized manner using ZooKeeper.

Notice that when the cluster changes, the fewest number of _message processors_ actually migrate and most of them never move.

If one of the _nodes_ then leaves the cluster we're back down to 5. When this happens the remaining _nodes_ negotiate through ZooKeeper for to acquire the additional shards. None of the _message processors_ from the _nodes_ that stayed in the cluster needed to move.
