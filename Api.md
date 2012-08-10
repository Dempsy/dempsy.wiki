## <a name="appdev"></a> The Application Developer Api

`lib-dempsyapi` contains all of the classes, interfaces, and annotations that an "application developer" would need. Some of these we've seen already. A table with brief overview follows. These are expanded upon in more detail in later sections.

<table>
<tr>
<th> Element </th><th> Description </th>
</tr>
<tr>
<td> <a href="Simple-Example#wiki-messageprocessoraddressing">@MessageProcessor</a> </td><td> This is a class annotation that identifies the class of a <em>message processor prototype</em> </td>
</tr>
<tr>
<td> <a href="Simple-Example#wiki-messageprocessoraddressing">@MessageHandler</a> </td><td> This is a method annotation that identifies a method on a <em>message processor prototype</em> class (which must be annotated with a @MessageProcess annotation) as one that handles a message. The method so annotated must take a single object class which must follow the Dempsy <em>message</em> requirements and can also return a <em>message</em> if desired. </td>
</tr>
<tr>
<td> <a href="Simple-Example#wiki-messageprocessoraddressing">@MessageKey</a> </td><td> As described above, a Dempsy message class requires that one, and only one, method be annotated as a <em>message key</em>. </td>
</tr>
<tr>
<td> <a href="Activation">@Activation, @Passivation</a> </td><td> When Dempsy instantiates a <em>message processor</em> to handle a particular message, it's first @Activated and provided the message key. Also, when Dempsy removes a <em> message processor </em> it will @Passivate it first. </td>
</tr>
<tr>
<td> <a href="Output">@Output </a> </td><td> Dempsy can make calls on <em>message processors</em> based on a particular schedule rather than simply based on incoming data. Methods annotated with the @Output call will be invoked at these scheduled times, and the data they return, if a compliant Dempsy <em>message</em>, will be passed on </td>
</tr>
<tr>
<td> <a href="Eviction">@Evictable</a> </td><td> Dempsy can remove unused message processors from the container. This behavior is fully controlled by the application developer</td>
</tr>
<tr>
<td> <a href="Simple-Example#wiki-adaptors">Adaptor</a> </td><td> The <em>Adaptor</em> interface is implemented by the application developer to adapt Dempsy to external sources of data.</td>
</tr>
<tr>
<td> <a href="Pre-instantiation">KeySource</a> </td><td> Dempsy can pre-create all <em>message processors</em> at start-up rather than simply based on incoming data. The application developer will implement the <em>KeySource</em> interface to provide the domain of the key-space to Dempsy.</td>
</tr>
</table>

Next section: [The _Message Processor_ Lifecycle](The-Message-Processor-Lifecycle)