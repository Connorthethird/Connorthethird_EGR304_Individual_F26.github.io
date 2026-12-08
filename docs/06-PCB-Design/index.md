
# PCB Design

**Connor Erwin | EGR 304 | Team 101**

## Individual Subsystem PCB

The custom two-layer PCB was designed using KiCad for the
weight-sensing subsystem of Team 101's Automatic Pet Food
Dispenser.

The PCB integrates the PIC18F57Q43 Curiosity Nano,
MCP6004 operational amplifier, voltage regulator,
fuse, load cell, and subsystem communication connections.

## Final ECAD Design

The following 3D renderings show the front and back of
the final PCB design generated using KiCad.

### Front PCB Design

![Front PCB Design](PCB_front.jpeg)

### Back PCB Design

![Back PCB Design](PCB_Back.png)

## Physical PCB Before Population

The following photographs show the manufactured PCB before
the components were installed and soldered. The board
includes copper traces, through-hole mounting locations,
component labels, and test points.

### Blank PCB — Front

![Blank PCB Front](IMG_2888.jpeg)

### Blank PCB — Back

![Blank PCB Back](IMG_2889.jpeg)

## Final Assembled PCB

The following photographs show the final assembled PCB
with the microcontroller, operational amplifier,
voltage regulator, fuse, resistors, capacitors,
LED, pushbutton, connectors, and load cell.

### Soldered PCB — Front

![Soldered PCB Front](IMG_3304.jpeg)

### Soldered PCB — Back

![Soldered PCB Back](IMG_3305.jpeg)

## PCB Design Decisions

The PCB was designed using a two-layer configuration
to provide sufficient space for routing power,
analog signals, and digital connections.

Ground copper pours were incorporated on the front
and back layers to provide ground return paths
and help reduce electrical interference.

Through-hole components were selected to simplify
manual assembly, soldering, troubleshooting,
and component replacement.

Three test points were incorporated into the design
to provide accessible locations for electrical
measurements and troubleshooting.

The power regulation circuitry converts the 9 V
input supply to 5 V for the subsystem components.
The MCP6004 operational amplifier conditions the
signal from the load cell for processing by the
PIC18F57Q43 microcontroller.

## PCB Design and Manufacturing Files

The following files provide the engineering design
and manufacturing documentation for the PCB.

- [Download Final KiCad Project](Connor101_KiCad_Project.zip)
- [Download Final Gerber and Drill Files](Connor101_Gerbers.zip)

## PCB Design Conclusion

The custom PCB provides a centralized hardware platform
for the weight-sensing subsystem. Integrating the
microcontroller, power regulation, and analog signal
conditioning circuitry onto a single board reduces
external wiring and supports integration with the
automatic pet food dispenser.

The final assembled board also incorporates additional
wiring connections and a cartridge fuse. The experience
of designing, manufacturing, and assembling this PCB
provided practical knowledge of circuit design,
component placement, routing, soldering, and
hardware integration.
