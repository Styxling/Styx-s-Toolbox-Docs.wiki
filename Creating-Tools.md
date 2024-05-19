## The basics
First, create a ModuleScript or use the one provided inside the template's "Tools" folder. This will go into your "Tools" folder. This ModuleScript is referred to as a tool.

Your module will need to return a set of functions. **To be crystal clear: these must be FUNCTIONS, not methods.** The toolbox cannot work _directly_ with custom classes.

If your tool needs to access the plugin mouse, it will need to get it from the toolbox's top-level plugin script. This is part of why that BindableEvent named Bindable exists! If you invoke the bindable and send through "mouse" as the first argument, it will return the plugin mouse.

If your tool doesn't need to be active at all times (EX: your tool does things via you clicking on places in the workspace, but you'd rather it not do that if you have another tool open) you'll need for your tool to have the following functions:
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

[Bindable Keys](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Bindable-Keys)<br>
[The Built-In Util](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/The-built%E2%80%90in-Util)