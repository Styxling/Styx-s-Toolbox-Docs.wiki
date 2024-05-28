Note: Much of this page only came to be because I, in my infinite wisdom, didn't realize until much later that you could get the plugin class from any script other than the top level script of the plugin. It is recommended that you use something like this instead of anything on this page save for the "openColorPicker" function:
```lua
local plugin = script:FindFirstAncestorWhichIsA("Plugin")
```

***

The [BindableFunction](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki#understanding-the-structure) can return and/or execute a number of useful functions for your tools, giving your tools the same abilities as the top-level plugin script without needing to get the plugin. When invoking the bindable, the first argument passed will ALWAYS be a string which tells the PluginCore script what to do.

[It is highly advised that you familiarize yourself with the plugin class.](https://create.roblox.com/docs/reference/engine/classes/Plugin)

```lua
Bindable:Invoke("mouse")
	-- Returns the plugin mouse

Bindable:Invoke("save", KEY : string, VALUE : any)
	-- Saves the VALUE to the plugin JSON file at the address of the KEY via the "SetSetting" method of "plugin".

Bindable:Invoke("save", DICTIONARY : {})
	-- Saves multiple different pieces of data at once using the key/value pairs of the provided dictionary.

Bindable:Invoke("load", KEY : string)
	-- Returns the value associated with the key from the JSON file containing plugin settings.

Bindable:Invoke("load", TABLE : {})
	-- By sending through a table of strings, such as {"settingName", "anotherSetting"}, this returns a dictionary using these strings as keys whose values are pulled from the plugin settings JSON.

Bindable:Invoke("openColorPicker", COLOR : Color3 | BrickColor, FUNCTION : (Color3))
	-- Opens the custom color picker for your use. 
	-- The color passed through is the "default" color that the picker will start on and return if the "cancel" button is pressed, and the function passed is what the picker will execute any time the color is changed, allowing for live updates to whatever you're recoloring. 
	-- If the color picker is opened while the picker is still open, the color picker will run its cancel function before setting up the new color and function.
	-- If the COLOR argument is a BrickColor value, the picker will automatically open in BrickColor mode. Note that the value sent to the function will ALWAYS be a Color3 value, however you can easily convert it to a BrickColor value.
```

If you wish to run a method of plugin, the string will be one of the methods of plugin and the following arguments the same arguments you want passed to the method.
```lua
Bindable:Invoke(METHOD : string, ...)
	-- If you wanted to execute plugin:OpenScript(script : LuaSourceContainer, lineNumber : number) you'd do something like
	-- Bindable:Invoke("OpenScript", workspace.script, 10)
```

If what you want from the plugin is a property, simply send the property name as the first argument.
```lua
Bindable:Invoke(PROPERTY : string)
```