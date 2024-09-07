## Please make sure you have the latest version of Create Legacy added as dependency.

To start, create a class either:
- extending CreateAddon (for hard dependency)
- implementing ICreateAddon (for optional dependency)

Make sure that for the functions `getCreateVersion()` and `getKineticVersion()` that you **copy** the numbers found in `CreateLegacyModData`.
(That means you should, for example, make `getCreateVersion()` return 6 and not `CreateLegacyModData.VERSION_NUMBER`!)

The function `getLoadPriority()` is for setting the load priority. Make it return 0 if you don't care.

To register your mod as a create addon, call `CreateAPI#registerAddon(ICreateAddon yourAddon)`

## Creating a new kinetic component

Creating a kinetic component may seem daunting, but it is actually really quite shrimple.
It exists of two parts: the TileEntity implementing `IKineticTE` and the block itself.
If the block has shaft / cogwheel, the block should implement `IHasRotation` as well.

### The @Overridable functions and how to use them

`getStressImpact()`: The Stress Impact of the kinetic object. Will be multiplied by the network speed.

`getMinimalSpeed()`: The minimal amount of speed needed for the machine to work.

`isConsumer()`: Returns `true` if the machine should consume SU.

`getStressCapacity()`: How much SU this machine should provide to the network. Multiplied by the speed produced by the machine.

`getProducedSpeed()`: How much speed the machine produces. Only matters if `isGenerator()` is true.

`isGenerator()`: Returns `true` if the machine generates speed and/or SU.

`ignoreOverstress()`: Returns `true` if the machine should still be activated while the network is overstressed.