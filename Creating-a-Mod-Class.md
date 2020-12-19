This tutorial assumes you have already [configured your workspace](/wiki/Configuring-your-Workspace).

## This tutorial only works for SL 2.0 and above.

**Note**: Mod classes are only useful for getting mod Configuration and doing certain tasks before, during or after StationLoader loads mods. It is generally recommended to store all configuration fields inside your mod class for ease of use.

### Initial Mod Class Setup
You will want to create a class in a package either named after yourself, or a website your own.  
e.g.: `net.glass-launcher` or `calmilamsy`

You will want to name it after your mod, and the name must be in PascalCase.
e.g.: `MyMod`

Inside the line which says `public class MyMod {`, add in `implments StationMod`.  
e.g.: `public class MyMod implements StationMod {`  
You will also want to import the `StationMod` interface.

Next you need to add in the missing methods, in IntelliJ, click on the `implements StationLoader` line and press `ALT + ENTER`. There should be a context menu with the option to `Implement methods`. Click on that and press `OK`.

There should now be an `init()` method. Most mods will only use this to load config.

### Getting Your Config
Create a `public static Configuration config;` line inside your class, importing the `Configuration` interface.

Next, create a new line in the `init()` method and put in `config = getDefaultConfig();`.

You have now set up a basic mod class.