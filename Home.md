## Introduction

Styx's Toolbox, simply referred to as the toolbox for the rest of the documentation, is a plugin for Roblox studio born out of my very, very cluttered plugin menu. Having made a number of plugins for my own personal use, I became tired of having them taking up space and figured they would work well as a mega plugin that would simply serve as a hub for these custom tools. It quickly snowballed into something much grander, eventually requiring most of its code to be redone from scratch for the sake of clarity, polish, and usefulness.

This wiki serves to guide you through the process of creating custom tools for Styx's Toolbox. I'm extremely proud of the toolbox and hope that you'll find creating your own additions to it to be an easy process once learned.

## Creating a plugin to house addon content.
The toolbox loads addon content from other plugins, allowing you to store your addon content as a local plugin or publish it for others to use.

To create an addon plugin, do the following:
1. In the toolbox plugin widget, navigate to the settings (gear icon in the upper left corner of the main menu) and scroll to the bottom. 
2. You'll find a button labeled "Spawn Template" which will create a template plugin and template tool for you. _It is important that you use the template as it contains vital code and attributes that the toolbox needs to find your addons._
3. Create your tools. (We'll be skipping this for the moment)
4. Test your tools. (once again, we're skipping this for the moment)
5. Publish the addon plugin or save it as a local plugin. Upon publishing/saving it, its contents automatically be added to the toolbox. _If you don't know how to publish a plugin, [here's a link to the official Roblox guide on it!](https://create.roblox.com/docs/studio/plugins)_

# Creating Tools
There are several components to creating tools to cover, so first we'll be covering some baseline knowledge you'll need for making tools no matter how you decided to go about creating them.

## Addon Plugin Structure
```lua
Top-Level Folder
	PluginCore : Script		-- A script that is best left alone, other than being renamed. Don't edit the code within! It also has the attribute ToolboxEnabled which is what the toolbox checks for to find valid addons.
		Utils : Folder 		-- Contains modules utilized by tools
		Tools : Folder		-- Stores your addon's tools
```

## Addon Tool Structure
Tools, too, have a structure they must follow. The top-level object must be a ModuleScript with a few attributes:
```
Creator : string		The name of the creator to be displayed in the toolbox
Enabled : boolean		If the tool is enabled. If this is set to false, the toolbox won't load it
Icon : string			An Image ID to appear on the toolbox's main menu
IconColor : Color3		The ImageColor tint of the icon
```

## The Toolbox Structure

You'll need a basic idea of the structure of the toolbox so you can access things like the plugin mouse.
The structure is as follows:
```lua
Top-Level Plugin Object
	Utils : Folder 			-- Contains modules utilized by tools
		Main : ModuleScript 	-- The primary included util module. Documentation is linked below and to the right of this page
	Tools : Folder			-- Stores all toolbox tools, including addons
	Bindable : BindableEvent	-- Expands some functionality for addons and other official systems
	Interface : ModuleScript	-- Manages interfaces for tools
```
Your addon's tools will be moved into the toolbox's tools folder, as will the addon's utils be moved into the toolbox's utils folder. This will all happen before your tool modules have require() used to get their contents, so rest assured that the utils will be in the proper place before that happens.

## The Content of a Tool Module
Your module will need to return a set of functions. **To be crystal clear: these must be FUNCTIONS, not methods.** The toolbox cannot work _directly_ with custom classes.

If your tool doesn't need to be active at all times (EX: your tool does things via you clicking in the workspace, but you'd rather it not do that if you have another tool open) you'll want your tool to have the following functions:
```lua
local tool = {}
function tool.Activate() -- The toolbox will run this when it brings up your tool's UI
	-- Does something
end
				
function tool.Deactivate() -- The toolbox will run this when it closes up your tool's UI
	-- Undoes something
end
	
return tool
```
If the above functions don't exist, the toolbox simply won't run them, so if you don't have a need for them don't feel inclined to include them.

If you want access to some useful helper functions and/or want your tool's actions to easily be recorded to ChangeHistoryService, pay the [The Built-In Util](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/The-built%E2%80%90in-Util) page a visit.

## Your tool's interface.

If you plan to use your own interface made entirely by your own hand, you can skip right on over to [Interface Part 3: 100% Custom UI](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-3:-100%25-Custom-Interfaces).

If you want the toolbox to have an active hand in building/managing your UI, there are two methods to chose from:

### [The Instructive Method](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method))
The simpler of the two methods that trades functionality for simplicity. For especially simple tools where you only need the user to input a few variables then press "GO", this is probably the method you'll want to use.

### [The Constructive Method](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Constructive-Method))
This method allows for far more complex UIs. The toolbox will still do some of the heavy lifting, creating the interface elements and handling some of their behavior, but you get far more control over said behavior. This comes at the cost of some additional complexity and being more involved.
