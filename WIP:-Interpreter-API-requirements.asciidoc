= Interpreter API requirements

Michael Haberler, 4/2014

== Problem statement

Interpreters in LinuxCNC are used to convert some language like RS274NGC into a sequence of machine primitives called canon(ical) commands.

The current embedding of an interpreter within LinuxCNC has the following characteristics:

1.  the control flow is as inverted

control flow 

statically linked canon
single binary 


selectable
multiple interps
block/ restart
control structure
embedding existing languages
preview


== Requirements

* Any interpreter 

multiple canons
multiple output channels