Welcome to the microlight wiki!

The project is an attempt to show what can be done with modest resources to build a
dimmable low-voltage lighting system as a hobby project. It is based on the
ESP8266-based WemosD1 Mini device, available from many sources at around $5,
and MicroPython, an open source version of the Python programming language
for microcontroller hardware.

At present I have a working breadboard that seems capable of driving sensible
amounts of illumination given a sufficiently powerful DC current source.
It reads an analogue voltage and asserts a proportional drive on a PWM-encoded
output pin that drives (through an inverting level converter) a power
MOSFET in series with the lamp(s).

Once I find a way to do it I'll publish a circuit diagram. I do not in
any way consider the design complete, and will happily discuss possible improvements.

Discussions of the software and hardware design should take place though notebooks
as far as possible, though clearly some code will require supporting hardware that
can't use notebooks (microcontrollers have their limit).

Anyone is welcome to roll their sleeves up on this project, and if you want to come
in to learn that's fine - that's what I'm doing!

Steve Holden
16 June, 2019

