= Scope =

This outline addresses the requirements described in 

== Mapping onto zeroMQ ==

The recommended approach for a flow-controlled queue device with zeroMQ is a http://hintjens.com/blog:15[queue with credit-based flow control]. The mechanism outlined there shows a single consumer queue, 
