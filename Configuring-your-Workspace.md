## This tutorial works for all versions of SL.

### Build.gradle
1. If you havent already, grab a copy of the [BIN Fabric Example Mod](https://github.com/calmilamsy/BIN-fabric-example-mod/), extract it somewhere and open it in InteliiJ.  
2. Add this to your build.gradle in the SECOND repositories entry (~line 33):  
`maven { url "https://maven.glass-launcher.net/repo"}`  
3. Then add this to the end of your dependencies (~line 68):  
`modImplementation "net.modificationstation:StationLoader:1.3.1:dev"`  

### Note:  
You will likely also want to install HMI-Fabric (unofficial port to SL by calmilamsy) for debugging your items and recipes.  
If so, download the latest **-dev** jar for HMI from [here](https://maven.glass-launcher.net/repo/net/glasslauncher/HMI-Fabric/) and put it in your `run/mods` folder.

Then reimport your Gradle project.

### Gradle.properties
1. Open `gradle.properties` with notepad++ or any other text editor that is **NOT** normal notepad.
2. Where `mod_version` is, set it to any [Semantic](https://semver.org) compliant version you want. Ideally 1.0 if it is the first version of your mod.
3. Where `archives_base_name` is, change it to what your mod file should be called. Do not add the version to the file name.
4. (Optional) Where `maven_group` is, set it to your maven group to publish under. I do not recommend touching this if you dont know how to use maven.

### Fabric.mod.json
1. Open `src/main/resources/fabric.mod.json` with notepad++ or whatever you use.
2. Set the value of `id` to what you want your mod ID. It should be short (ideally <25 chars), have no spaces and be all lowercase.
3. Set the value of `name` to your own mod name. This can be whatever you want.
4. Set the value of `description` to your own description. It should be brief but informative.
5. Set the value of `authors` to be your name.
6. Set the value of `contact` to be your website/github repo.
7. Set the value of `license` to be whatever license you want to use. For CC licenses, see https://creativecommons.org/share-your-work.
8. Go to `icon` and replace `modid` with your own mod ID.
9. Remove the `main` entry from `entrypoints`, but do not get rid of `entrypoints` as you will need it later.
10. Go to `mixins` and remove the whole `mixins` entry.
11. Add a comma (`,`) to the end of the minecraft entry in `depends` and add in: `"stationloader": "1.3*"`, replacing `1.3*` with `1.4*` if you plan on using `1.4`.

### File Names
1. Rename `src/main/resources/assets/modid` and replace `modid` with your own mod ID.
2. Rename `src/main/resources/modid.mixins.json` and replace `modid` with your own mod ID. Dont delete this, as you might want to use this later for one reason or another.
3. Delete `src/main/net`. You dont need the example mod code, as it isnt for StationLoader.