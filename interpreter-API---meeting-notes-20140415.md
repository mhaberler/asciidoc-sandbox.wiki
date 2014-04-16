Alex Rössler, Michael Haberler

related documents and issues:
* https://github.com/mhaberler/asciidoc-sandbox/wiki/Interpreter-API-requirements
* https://github.com/mhaberler/asciidoc-sandbox/wiki/Interpreter-control-flow-explained
* https://github.com/machinekit/machinekit/issues/106
* https://github.com/machinekit/machinekit/issues/134

== backdrop

The 'remotification' of HAL has made good progress and can be introduced piecemeal since there is no direct intrusion into task/interpreter/UI - piecemeal migration possible (gladevcp already works remotely).

This is more intricate with the task/interpreter/motion/UI complex. Thanks to a lack of clearly defined API's and the intimate mingling of NML it is hard to revamp this whole complex in one go; chances are high that we're left with a nonworking build for weeks if not months, and that is undesirable. We were therefore looking for a more piecemeal approach where each milestone shows a step accomplished and can be verified in functionality and performance.

We started out from the Interpreter API requirements thread, the goal being to define a next step towards restructuring the ask/interpreter/motion/UI complex, and breaking down the overall process into more manageable steps with tangible results at each stage.

Our overall approach to this now looks like so:

. focus on Interpreter API and Preview/Progress display first: make the canon layer support several output formats (NML, protobuf, "SAI canon" (debug text), maybe JSON - as needed), as well as several output methods (interp_list, zeromq, text output, maybe Websockets to transport JSON) (much of it is done already). 
. Preview: chosen 'to go first' because it 
.. enables parallel work on the UI support of same (Qt5, maybe WebGL)
.. because it is much more performance critical than the actual machining execution path
.. once we work out the basics of interfacing/API work can then progress in parallel
.. we have something to show beyond vaporware ;)



== topics: ==