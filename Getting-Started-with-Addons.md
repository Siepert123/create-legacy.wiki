## Please make sure you have the latest version of Create Legacy added as dependency.

To start, create a class:
- implementing ICreateAddon
- annotated with `@CreateAddon`
OR
- extend `AbstractTileEntityKinetic`

Annotated classes must implement `com.melonstudios.createapi.ICreateAddon`
Classes annotated with `@com.melonstudios.createapi.CreateAddon` need to supply (the addon's) modid and the versions of create and the kinetic system that it was made for. Values can be retrieved from `com.melonstudios.createlegacy.CreateLegacy` Optionally, a loadPriority can be supplied, this will otherwise default to 0.
 
Example:
   `@CreateAddon(modid = "exampleaddon", createVersion = 8, kineticVersion = 3)`
   `public class MyCreateAddon() {`
       `// your code here`
   `}`

## Creating a new kinetic component

Creating a kinetic component may seem daunting, but it is actually really quite shrimple.
It exists of two parts: the TileEntity implementing `IKineticTileEntity` and the block itself.
It is recommended that, within your mod, you create your own version of our `AbstractTileEntityKinetic` to make it easier for you to make many of them, or just extend ours, your choice.

### The @Overridable functions and how to use them
The functions in `IKineticTileEntity` have javadoc descriptions, and you can look at `AbstractTileEntityKinetic` to see our implementation.
