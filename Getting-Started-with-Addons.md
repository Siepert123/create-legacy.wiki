## Please make sure you have the latest version of Create Legacy added as dependency.

To start, create a class either:
- extending CreateAddon (for hard dependency)
- implementing ICreateAddon (for optional dependency)
- annotating with `@CreateAddon`

Make sure that for the functions `getCreateVersion()` and `getKineticVersion()` that you **copy** the numbers found in `CreateLegacyModData`.
(That means you should, for example, make `getCreateVersion()` return 6 and not `CreateLegacyModData.VERSION_NUMBER`!)

The function `getLoadPriority()` is for setting the load priority. Make it return 0 if you don't care.

To register your mod as a create addon, call `CreateAPI#registerAddon(ICreateAddon yourAddon)`

To automagically detect your mod, annotate your main addon class (the one that could implement `ICreateAddon`) with `@CreateAddon` and supply the parameters. ICreateAddon's duplicate functions have been deprecated.

## Creating a new kinetic component

Creating a kinetic component may seem daunting, but it is actually really quite shrimple.
It exists of two parts: the TileEntity implementing `IKineticTE` and the block itself.
If the block has shaft / cogwheel, the block should implement `IHasRotation` as well.

### The @Overridable functions and how to use them

`double getStressImpact()`: The Stress Impact of the kinetic object. Will be multiplied by the network speed.

`int getMinimalSpeed()`: The minimal amount of speed needed for the machine to work.

`boolean isConsumer()`: Returns `true` if the machine should consume SU.

`double getStressCapacity()`: How much SU this machine should provide to the network. Multiplied by the speed produced by the machine.

`int getProducedSpeed()`: How much speed the machine produces. Only matters if `isGenerator()` is true.

`boolean isGenerator()`: Returns `true` if the machine generates speed and/or SU.

`boolean ignoreOverstress()`: Returns `true` if the machine should still be activated while the network is overstressed.

`void setUpdated()`: set updated

`void kineticTick(NetworkContext)`: Code to run each kinetic tick

`void passNetwork(NetworkContext context, EnumFacing source, boolean srcIsCog, boolean srcCogIsHorizontal, boolean inverted)`:

`int getRS()`: get rotationspeed