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

Next section: [The _Message Processor_ Lifecycle](The-Message-Processor-Lifecycle)