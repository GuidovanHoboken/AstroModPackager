AstroModPackager Help and Information

Introduction
AstroModPackager is a tool designed to simplify the process of preparing, organizing, and packaging Astroneer mods after cooking them in Unreal Engine. This document explains how to set up the required environment, how to create new mods, and how to manage existing ones.

Getting Started

1. Download AstroModPackager.zip.
2. Extract all files into your downloads folder. These files will be removed later.
3. Open AstroModPackager.exe.
4. When prompted to initialize the modding environment, select Yes.
5. Choose a location (for example your Documents folder) where the program will create the AstroneerModding directory.
   This directory may be moved later, but the internal folder structure must remain unchanged. Changing the structure will cause the program to fail.
6. The program will close and reopen after copying itself into AstroneerModding/Tools/AstroModPackager. It also attempts to delete the original executable.
7. You will now be prompted to download the required tools: the ModdingKit, AstroModloader-Classic, and Repak. Selecting Yes will open the download pages for each tool. If you already have these tools from a previous setup, you may reuse them.
   Place the tools in the following locations:
   ModdingKit goes into AstroneerModding/Files/ModdingKit
   Modloader goes into AstroneerModding/Tools/Modloader
   Repak goes into AstroneerModding/Tools/Repak
   These tool locations can technically be changed, but it is recommended not to do so. The program will automatically detect them as long as they are somewhere inside the AstroneerModding directory. Once all three tools are detected, this prompt will not appear again. You can view which tools were detected in the Global Settings tab.
8. AstroModPackager is now fully functional.

Creating New Mods
AstroModPackager can automatically generate all necessary folders for new mods. All mods must be located in AstroneerModding/Files/Mods.

1. Go to the Mod Creator tab.
2. Enter the required details for the new mod. Only the mod name and author are required. All other fields are optional, including an optional readme and license file which will be included in both the .pak and .zip versions of the mod.
3. Click Create new mod to generate the mod folder structure.
4. You may choose to open the mod directory when prompted, but this is optional.
5. The Reset button clears all text fields in the Mod Creator.

Managing Existing Mods
All existing mods must follow this folder structure:
AstroneerModding/Files/Mods/AuthorName/ModName/ModVersions/Version1/

This structure is created automatically by AstroModPackager. To manage mods:

1. Go to the Mods tab.
2. Select a mod from the dropdown menu. By default, the latest version will be shown.
3. Use the version dropdown to switch between available versions.
4. The menu displays the mod folder path and the metadata file for the selected version.

Creating New Mod Versions
To create a new version of an existing mod:

1. Click the plus button next to the version dropdown.
2. Enter the new version number and the mod priority when prompted.
3. The new version will inherit the metadata.json file (with the version number updated automatically), as well as the readme.txt and license.txt files from the previous version.

Features in the Mods Tab
Open mod dir button opens the main directory of the mod.
Open cooked dir button opens the ModdingKit cooked directory for the mod.
Open raw dir button opens the ModdingKit content directory for the mod.
Open metadata file button opens the selected version’s metadata.json file in your default text editor.

Sync metadata buttons:
Sync text from file updates the metadata textbox using the contents of the actual metadata.json file.
Sync text to file writes any changes from the textbox back into the metadata.json file.

Create .pak file button copies all cooked files into the selected version’s directory and then compresses them into the .pak file used by the game.

Open version dir button opens the directory containing the selected version’s files and .pak file.

Open modloader button opens AstroModloader-Classic.

Compress mod for upload button copies the readme.txt and license.txt into the root mod directory so they will be included inside both the .pak file and the final .zip archive. It then compresses the .pak and .txt files into a .zip file for distribution.

Recommended Workflow
The most efficient workflow after cooking your mod in Unreal Engine is as follows:

1. Create a new version of your mod.
2. Update the metadata if necessary.
3. Use Create .pak file to copy cooked files and generate the .pak file.
4. Use Open version dir to access the folder containing the .pak file.
5. Use Open modloader to launch the game and test your changes quickly.
6. When ready to publish, use Compress mod for upload to generate an upload-ready .zip file located in the version directory.
