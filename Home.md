# Welcome to the GT++ wiki!
## A whole new tier of tech for Gregtech 5.8 & 5.9 Experimental.

Here I may or may not add info on what this mod contains!  
I will Happily take the form of code criticism or suggestions in the form of PRs  
[Click here for the downloads page.](https://github.com/draknyte1/MiscUtilities/wiki/Downloads!)  
[Feature List](https://github.com/draknyte1/MiscUtilities/wiki/Features)

### Alkaluscraft
Maybe check out my modpack too? [Click here for some information, at least. ;)](http://mc.alkaluscraft.top/server/ClientDownload.php)


## Features:

New Machines & Multiblock Structures for GT5.  

This basically equals out to a whole new tier to progress through while trying to to get MAX tier!  

New Items for xcompat between > 20 mods.  

Some handy items, including a 3x3 pickaxe and an axe which cuts entire trees. (Saves using other mods)

### Mods Supported (There is others, but these are the main ones)

        if (Loader.isModLoaded("gregtech") == true ){
			Gregtech = true;			
			totalMods++;
		}
		if (Loader.isModLoaded("EnderIO") == true){
			EnderIO = true;
			totalMods++;
		}
		if (Loader.isModLoaded("BigReactors") == true){
			Big_Reactors = true;
			totalMods++;
		}
		if (Loader.isModLoaded("IC2") == true){
			IndustrialCraft2 = true;
			totalMods++;
		}
		if (Loader.isModLoaded("simplyjetpacks") == true){
			Simply_Jetpacks = true;
			totalMods++;
		}
		if (Loader.isModLoaded("rftools") == true){
			RFTools = true;
			totalMods++;
		}
		if (Loader.isModLoaded("Thaumcraft") == true){
			Thaumcraft = true;
			totalMods++;
		}
		if (Loader.isModLoaded("ExtraUtilities") == true){
			Extra_Utils = true;
			totalMods++;
		}
		if (Loader.isModLoaded("PneumaticCraft") == true){
			PneumaticCraft = true;
			totalMods++;
		}
		if (Loader.isModLoaded("MorePlanet") == true){
			MorePlanets  = true;
			totalMods++;
		}
		if (Loader.isModLoaded("ForbiddenMagic") == true){
			ForbiddenMagic  = true;
			totalMods++;
		}
		if (Loader.isModLoaded("CompactWindmills") == true){
			CompactWindmills  = true;
			totalMods++;
		}
		if (Loader.isModLoaded("Railcraft") == true){
			Railcraft  = true;
			totalMods++;
		}
        if (Loader.isModLoaded("Growthcraft") == true){
			Growthcraft  = true;
			totalMods++;
		}
		if (Loader.isModLoaded("CoFHCore") == true){
			CoFHCore  = true;
			totalMods++;
		}
		if (Loader.isModLoaded("Forestry") == true){
			Forestry  = true;
			totalMods++;
		}
		if (Loader.isModLoaded("MagicBees") == true){
			MagicBees  = true;
			totalMods++;
		}
		if (Loader.isModLoaded("psychedelicraft") == true){
			Psychedelicraft  = true;
			totalMods++;
		}
        if (Loader.isModLoaded("ImmersiveEngineering") == true){
			ImmersiveEngineering  = true;
			Utils.LOG_INFO("Components enabled for: ImmersiveEngineering");
			totalMods++;
		}
		if (Loader.isModLoaded("ExtraBees") == true){
			ExtraBees  = true;
			Utils.LOG_INFO("Components enabled for: ExtraBees");
			totalMods++;
		}
		if (Loader.isModLoaded("ThermalFoundation") == false){
			ThermalFoundation  = false;
			Utils.LOG_INFO("Components enabled for: ThermalFoundation - This feature will disable itself if you add TF.");
			totalMods++;
		}
		else if (Loader.isModLoaded("ThermalFoundation") == true){
			ThermalFoundation  = true;
			Utils.LOG_INFO("Components disabled for: ThermalFoundation - This feature will enable itself if you remove TF.");
			//totalMods++;
		}
		if (Loader.isModLoaded("ihl") == true){
			IHL  = true;
			Utils.LOG_INFO("Components enabled for: IHL");
			totalMods++;
		}  