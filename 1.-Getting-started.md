# NOTE: The WIKI is not done yet

## Getting started with modding
Modding FalloutShelter using FSLoader is done in C#. The game will be modified to use the FSLoader which will handle different hooks to different methods in the game allowing multiple mods to be used at the same time.

### Requirements
* An installation of FalloutShelter (Steam or Beth.NET)
* Visual Studio (2015 Community)
* C# programming skills

### Setting up the modding environment
#### 1) Creating the patched "Assembly-CSharp.dll"
In this step the original "Assembly-CSharp.dll" is modified, it is basically prepared for modding. All of the private classes, methods and fields are set to public so modders can access everything then might need.

1. Download the FSLoader toolset using [this link](#).
2. Open FSModTool and select the "Prepare DLL" tab (Note: If you have FSSE for Windows on your computer you can place the mod tool in the same directory and the mod tool will be able to use the FSSE config to find the installations of the game).
3. Browse the "Assembly-CSharp.dll" from the "FalloutShelter_Data\Managed" folder.
4. Create a folder where you will be able to keep files releated to FalloutShelter modding.
5. Browse the output path.
6. Press the "Patch" button (Note: This will take some time, but it only needs to be done once per FalloutShelter version).

#### 2) Creating a VisualStudio project
This project will hold your mod code and will be loaded by the FSLoader.

1. Create a new "Class library" project in Visual Stduio using .NET 3.5.
2. Create a "DLLs" folder in the project and copy the "mscorlib.dll" from the Fallout Shelter "Managed" folder to your new folder.
3. Unload the project (Right click) then edit the project (Right click again).
4. Add the following code into the "PropertyGroup" which has a "ProjectGuid" in it:
```
<NoStdLib>True</NoStdLib>
```

Modified PropertyGroup example:
```
<PropertyGroup>
    <Configuration Condition=" '$(Configuration)' == '' ">Debug</Configuration>
    <Platform Condition=" '$(Platform)' == '' ">AnyCPU</Platform>
    <ProjectGuid>{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}</ProjectGuid>
    <OutputType>Library</OutputType>
    <AppDesignerFolder>Properties</AppDesignerFolder>
    <RootNamespace>...</RootNamespace>
    <AssemblyName>...</AssemblyName>
    <TargetFrameworkVersion>v3.5</TargetFrameworkVersion>
    <FileAlignment>512</FileAlignment>
    <SccProjectName>SAK</SccProjectName>
    <SccLocalPath>SAK</SccLocalPath>
    <SccAuxPath>SAK</SccAuxPath>
    <SccProvider>SAK</SccProvider>
    <NoStdLib>True</NoStdLib>
    <TargetFrameworkProfile />
</PropertyGroup>
```

5. Then add the following lines to include the new "mscorlib.dll":
```
<ItemGroup>
   <Reference Include="mscorlib">
       <HintPath>DLLs\mscorlib.dll</HintPath>
   </Reference>
</ItemGroup>
```

6. Reload the project (Right click).
7. Add the "FSLoader.dll" and the patched "Assembly-CSharp.dll" to the references, also remove the unnecessary ones (like "Microsoft.CSharp", "System.Data" etc.)

[Next step: Creating a simple mod](Creating-a-simple-mod)

### Useful links
[FSModTool guide](#)

[FSLoader API guide](#)

[Mod pack source code](../tree/gh-pages/Mods/ModPack)