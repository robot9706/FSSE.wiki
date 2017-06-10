# NOTE: The WIKI is not done yet

## FSModTool
FSModTool is a tool intended for modders, it has basic features to prepare files for modding, install mods with control over the process, check modded assembly metadata and find signatures for hooks.
There are two versions: the GUI and the command line.

### GUI version
The GUI version is the "FSModTool.exe" in the toolset. This tool can also use the "fsse.cfg" created by the Windows version of FSSE. This file can contain the installation locations of different platforms of the game (if it's setup correctly, FSSE "Settings" menu). If the settings are correct instead of browsing the "Assembly-CSharp.dll" you will get an option to select it from a list (based on the platforms).

The tool has multiple tabs:
* PrepareDLL: This tab is used to prepare the "Assembly-CSharp.dll" for modding. This means every class and method are changed to public, and a public property for each private field will be generated. So modders can access everything they might need.
* Metadata: This tab can be used to read the patch metadata from a patched assembly, this includes the patcher version and a list of methods which are hooked to FSLoader.
* Patcher: This tab can be used to hook methods to FSLoader, settings can also be saved to presets which is useable by the command line version for development.
* Signatures: This tab can be used to find signatures of different methods. These signatures are required for the "Hook" attribute.

#### Patcher tab:

### Command line version
This is the "FSModToolCMD.exe" in the toolset. The tool has a built in parameters guide ("FSModToolCMD.exe ?"). It uses the GUI version so the two versions have to be in the same folder.
The basic usage is: "FSModToolCMD.exe [command] {command parameters} {additional parameters}".

The following commands are available:
* "prepare [input file] [output file]". This is the same as the "Prepare DLL" tab in the GUI version.
* "patch [parameters]/[FSModTool GUI preset path]". This is the same as the "Patcher" tab in the GUI version.

The patch command can be used in two ways:
* "[FSModTool GUI preset path]": In this case a "*.set" file is used to define all the parameters. This file can be created using the GUI version ("Patcher" tab, Preset button). Example usage: "FSModToolCMD.exe patch C:\FSModding\preset.set".
* "[parameters]": In this case all the parameters need to be defined:
1. -in=[input file] Specifies an input file (a prepared Assembly-CSharp.dll).
2. -out=[output file] The patched output file.
3. -ref=[reference folder] The folder which contains the dependencies of "Assembly-CSharp.dll" (usually the original "Managed" folder).
4. -fsloader=[FSLoader.dll] The path to the FSLoader.dll.
5. -mod=[mod dll] Path to a mod dll. This parameter can be used multiple times. The FSLoader.dll is automatically added to the mod dlls list.
Example: "FSModTool.exe patch -in=C:\Mod\Patched.dll -out=C:\Mod\Out.dll -ref=C:\FS\Managed -fsloader=C:\Mod\FSLoader.dll -mod=C:\Mod\MyMod.dll".

The only additional parameter is "-silent", if this parameter is used no progress report and error reporting will be done.