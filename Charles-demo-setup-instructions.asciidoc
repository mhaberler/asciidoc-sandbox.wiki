=  How to get the BeagleBone / remote UI demo running

right now the Android version still needs work, but the X version is ready, and you can use it to setup motor connection, led, switch already.

Depending on whether you use wifi and the BB as access point, a bit of config job is needed, see below. I assume for now you're running over eth0 (external access point).

== step 1: fetch and build - BB needs internet connection

 cd machinekit/src
 git pull mah rebase-ubc3
 make
 sudo make install

This should do. 

== start the demo locally on the BB:

This works as is only if a monitor is connected. If not, please review

   machinekit/src/hal/haltalk/examples/rundemo.sh

you might want to activate DISPLAY according to your setup so output goes over X somewhere else if the BB has no monitor.

=== run the machinekit/src/hal/haltalk/examples/rundemo.sh script

two windows come up: halscope, and the gladevcp motorctrl application. The shell script leaves halcmd running at a prompt, so you can look at pins, signals etc.

To end the demo, just ^D out of halcmd. This leaves the gladevcp panel running; it will try to reconnect. You might want to kill it though.

=== getting basic visual effects

in halscope, click 'Roll'.

in the gladevcp panel, do this:

- set lowpass gain (bottom slider) to say 0.1
- set max velocity to say 20
- set max acceleration to say 10

Now move the commanded position slider. You should see the position progress bar moving, as well as the velocity and accel bars. Halscope should show nice curves ;)

=== Integrating the demo with real hardware

I'm not going to tell you how to config your PRU stepper ;)

review  machinekit/src/hal/haltalk/examples/motorctrl.hal

the signal driving the motor is 'curr-pos' - link your stepper target position input to this pin. The range of this signal is from 0..100.

Led, switch on BB:

find the line in motorctrl.hal - right now the UI Led is looped remotely to the UI toggelbutton1. comment out the 'net' line below and connect GPIO in+out pins as needed:

# make led follow togglebutton for now:
net led motorctrl.led1 <== motorctrl.togglebutton1

In theory now the motor should be moveable, Led and switch should work both directions.


