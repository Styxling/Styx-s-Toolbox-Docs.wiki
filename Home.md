## Introduction

This wiki serves to guide you through the process of creating custom tools for Styx's Toolbox.

Styx's Toolbox, simply referred to as the toolbox for the rest of the documentation, is a plugin for Roblox studio born out of my very, very cluttered plugin menu. Having made a number of plugins for my own personal use, I became tired of having them taking up space and figured they would work well as a mega plugin that would simply serve as a hub for these custom tools. It quickly snowballed into something much grander, eventually requiring most of its code to be redone from scratch for the sake of clarity, polish, and usefulness.

I'm extremely proud of the toolbox and hope that you'll find creating your own additions to it to be an easy process once learned.

## Creating your plugin to house custom tools.
Open the toolbox in Roblox Studio, navigate to the settings (gear icon in the upper left corner of the main menu) and scroll to the bottom. You'll find a button labeled "Spawn Template" which will create a template plugin and template tool for you. It is important that you use the template as it contains vital code and attributes that the toolbox needs to find your custom content.

Publishing this plugin works the same as publishing any other plugin. Upon publishing, it will automatically be loaded into the toolbox.
If you don't know how to publish a plugin, [here's a link to the official Roblox guide on it!](https://create.roblox.com/docs/studio/plugins)

## Understanding the structure

Inside your template plugin you'll find two folders: "Tools" which is for storing tools (in the form of ModuleScripts as the top-level object) and "Utils" which stores anything you want your tools to have easy access to.

You'll need a basic idea of the structure of the toolbox so you can access things like the plugin mouse.
The structure is as follows:
```
  Top-Level Plugin Object
    Utils : Folder
    Tools : Folder
    Bindable : BindableEvent
```
The contents of your plugin's Utils folder will be moved into the toolbox's Utils folder, then your custom tools will be moved into the Tools folder. At that point, the tool modules will be run. Be mindful of what you name your stuff; the last thing you want is for a util module to share the name with another!

## The Basics of Tools
First, create a ModuleScript or use the one provided inside the template's "Tools" folder. This will go into your "Tools" folder. This ModuleScript is referred to as a tool.

Your module will need to return a set of functions. **To be crystal clear: these must be FUNCTIONS, not methods.** The toolbox cannot work _directly_ with custom classes.

If your tool doesn't need to be active at all times (EX: your tool does things via you clicking in the workspace, but you'd rather it not do that if you have another tool open) you'll need for your tool to have the following functions:
```lua
local tool = {}
function tool.Activate()
	-- Does something
end
				
function tool.Deactivate()
	-- Undoes something
end
	
return tool
```
Whenever the toolbox opens your tool (brings up its UI) it will run Activate and when the UI is closed it will run Deactivate. If these functions don't exist, the toolbox simply won't run them, so if you don't have a need for them don't feel inclined to include them.

If you need access to the PluginMouse or want to save user data between sessions, visit the [Bindable Keys](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Bindable-Keys) page.<br>
If you want access to some useful helper functions and/or want your tool's actions to be recorded to ChangeHistoryService, pay the [The Built-In Util](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/The-built%E2%80%90in-Util) page a visit.

If you want the toolbox to build a UI for your tool, visit [Interface Part 1: Toolbox builds it](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it).<br>
If you have your own UI, visit [Interface Part 2: You Make It](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-You-Make-It).