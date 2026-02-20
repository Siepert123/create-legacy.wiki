## Please make sure you have the latest version of Create Legacy added as dependency.
### [these instructions are for 26w02a and onwards!]

Creating an Addon does no longer require you to create a CreateAddon class.

## Creating a new kinetic component

Creating a kinetic component may seem daunting, but it is actually really quite shrimple.
It exists of two parts: the TileEntity extending `TileEntityKinetic` and the block itself.
It's good practice to have the block extend an already existing subclass of `BlockKineticBase`, but any `IRotate` block will work.

### The @Overridable functions and how to use them
In `IRotate` it will ask for a rotation axis and a shaft connection checker; `getRotationAxis(IBlockState state)` and `hasShaftTowards(World world, BlockPos pos, IBlockState state, EnumFacing side)` respectively.
If you wish to have your kinetic component include cogwheel connectivity, you must implement `ICogwheel`.

- `IRotate#hasShaftTowards()` checks whether the component has a shaft connecting to the `side` argument. Returns true if it does.
- `IRotate#getRotationAxis()` returns around what axis the component rotates. This should usually be the main shaft of the block; in certain cases however, such as in a gearbox, the axis should be the logical axis of the block.
- `ICogwheel#isLargeCog()` returns whether the cogwheel is large.
- `ICogwheel#isSmallCog()` returns whether the cogwheel is small.
- `ICogwheel#isDedicatedCogwheel()` returns whether the cogwheel is standalone, such as the default cogwheel blocks.

It's important to note that the axis that the cogwheel spins around is dictated by `IRotate#getRotationAxis()`!
