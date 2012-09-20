### [What can I do with the mod under the license?](#licenserights)
### [How do I enable classic (no custom blocks) mode?](#classicmode)
### [How do I control the growth of cracked sand?](#crackedsand)
### [How do I control where villages spawn?](#villagespawn)
### [How do I control which biomes are used in terrain generation?](#biomecontrol)
### [Can all vanilla biomes be disabled?](#disableall)
### [Why do some vanilla biomes appear even when I disable them?](#stubbornbiomes)
### [How do I properly install Minecraft Forge?](#forgeinstall)

<a name="licenserights"></a>
## What can I do with the mod under the [license](raw.github.com/ExtrabiomesXL/ExtrabiomesXL/master/MMPL-1.0.txt)?
Anything except claim it as your own, all without asking permission, including:
* Release it in a mod pack
* Reuse the source code (as long as you maintain the same license for your derivative work)

<a name="classicmode"></a>
## How do I enable classic (no custom blocks) mode?
You can disable custom blocks by setting their ids to 0 in the config file. The mod is designed to default to vanilla blocks when custom blocks are disabled, so you can enable "classic" mode by setting all custom block ids to 0.

<a name="crackedsand"></a>
## How do I control the growth of cracked sand?
Change settings in 'general' section of the config file (.minecraft/config/extrabiomes/extrabiomes.cfg). The settings are:
* _crackedsand.growth.enable_: Set this to true or false to tell cracked sand whether it should grow or not. This setting determines whether cracked sand is awake.
* _crackedsand.growthoutsidewasteland.allow_: If cracked sand growth is enabled above, this is set to true or false to control whether cracked sand may grow outside of a wasteland biome. This setting allows you to have growing cracked sand, without it having the potential to take over your world.

<a name="villagespawn"></a>
## How do I control where villages spawn?
Change settings in 'general' section of the config file (.minecraft/config/extrabiomes/extrabiomes.cfg). The settings are:
* 'biome'_.allowvillages_: Set this to true or false to let Minecraft know that it is alright to build villages in the specified biome. These settings give Minecraft building permits for custom biomes.
* _vanilla._'biome'_.allowvillages_: This is the same as above, only for the biomes that come with the game. These settings give Minecraft permits to build on Mojang property.

<a name="biomecontrol"></a>
## How do I control which biomes are used in terrain generation?
ExtrabiomesXL doesn't generate any terrain. Instead, ExtrabiomesXL informs Minecraft about the additional biomes and what parameters Minecraft should use when it decides to use one. You can use the config file to limit Minecraft's choice of biomes. Here's how:
<p>In the 'biome' section of the config file (.minecraft/config/extrabiomes/extrabiomes.cfg) adjust the following settings:
* 'biome'_.enablegeneration_: Set this to true or false to let Minecraft know whether you want it to use a biome when generating the overworld. These settings shape Minecraft's biome vocabulary.
* _vanilla._'biome'_.enablegeneration_: This is the same as above, only for the biomes that come with the game. These settings tell Minecraft whether it should forget what it knows.

<a name="disableall"></a>
## Can all vanilla biomes be disabled?
No. Mojang forces the use of some biomes such as Oceans and Ice Plains. The only vanilla biomes that can be disabled are the ones that have _vanilla._'biome'_.enablegeneration_ in the config file (.minecraft/config/extrabiomes/extrabiomes.cfg).

<a name="stubbornbiomes"></a>
## Why do some vanilla biomes appear even when they are disabled them?
Mojang blends biomes to vary terrain and help with transitions. The [Minecraft wiki](http://www.minecraftwiki.net/wiki/Biome) describes 'technical' biomes that are used in this way. For certain biomes, other vanilla biomes are used as 'technical' biomes. For example, when generating the plains biome, Minecraft uses the forest biome to mix in copses of trees within the plain. in this case, if you have disabled Forest but enable Plains, small bits of Forest will still appear because Mojang uses forests to create the Plain.

<a name="forgeinstall"></a>
## How do I properly install Minecraft Forge?
**Client / Single Player**

1. Download the [latest recommended universal build](http://jenkins.minecraftforge.net:7070/job/Forge/forge-recommended/). _Do not download the source archive._
2. Open that forge download with an archiver. I recommend [7zip](http://www.7-zip.org/).
3. Open the minecraft.jar file with your archiver (7zip).
4. Copy the files from inside the forge download into the minecraft.jar file.
5. __*On Windows and Linux*__, delete the META_INF folder.<br /><strong><em>On Mac</em></strong>, go into the META_INF folder and delete only the files which begin with 'MOJANG'. **Leave the rest untouched.**
6. Close both archives and run your client once. Exit the game without loading or creating a world.
7. If you have done everything right, you will now have a 'mods' folder in your .minecraft folder.

**Server**

1. Download the [latest recommended universal build](http://jenkins.minecraftforge.net:7070/job/Forge/forge-recommended/). _Do not download the source archive._
2. Open that forge download with an archiver. I recommend [7zip](http://www.7-zip.org/).
3. Open the minecraft_server.jar file with your archiver (7zip).
4. Copy the files from inside the forge download into the minecraft_server.jar file.
5. Close both archives and run your server once. Exit the game.
6. If you have done everything right, you will now have a 'mods' folder in the same folder where you run minecraft_server.jar.