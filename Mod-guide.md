# Create Legacy: Mod Guide
## Overview
Create Legacy is a backport of Create and functions similarly. From now on we will refer to Create as "modern Create" and Create Legacy as "Create" for simplicity.

## The Kinetic System
In Create, all components that "do" something participate in the kinetic system.

Based very loosely on real life kinetics, rotating components can have a rotation speed (measured in rotation speed RS) and induce a certain amount of stress (measured in stress units SU) on the network. "Generating" components dictate the network speed and increase the networks stress capacity per added generating component. Examples include the water wheel.

"Consuming" components perform actions and induce stress on the network. The stress induced on the network can be calculated by multiplying the network speed with the base stress consumption of the component. Examples include the millstone.

### Overstress
A network is overstressed when the combined actual stress consumption (product of network speed and sum of actor components' stress consumption) is higher than the combined actual stress capacity (product of network speed and sum of generator components' stress capacity).

When a network is overstressed, it will halt. To resolve overstress, more generating components can be added, or, consuming components removed.

## Network meters
Create includes two types of network meters by default: the stressometer and the speedometer. These two components are connected to the network and act like axles. When clicked they display a message detailing network stress capacity and consumption, and network speed respectively. These components can be read by OpenComputers and CC: Tweaked computers. More on compatibility later in this wiki.

## The Wrench and Directional Blocks
Many, or rather most of Create's blocks are directional. This means that they will face in a certain direction when placed and this could change if a face implementing functionality is exposed. To change the facing or direction of a block, click on the block while holding a wrench. Clicking on a block's face will rotate the block by 90° about the corresponding axis.