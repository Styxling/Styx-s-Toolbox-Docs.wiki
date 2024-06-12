Note: Much of this page only came to be because I, in my infinite wisdom, didn't realize until much later that you could get the plugin class from any script other than the top level script of the plugin. Because of this, this page has been removed from the original flow of the guide and instead serves as documentation for myself as some parts of the toolbox still require it.

If you stumbled your way here and are wondering how to get the plugin object from any script within a plugin, here's how you do it:
```lua
local plugin = script:FindFirstAncestorWhichIsA("Plugin")
```

***

When invoking the toolbox's BindableFunction, the first argument passed will ALWAYS be a string which tells the PluginCore script what to do.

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

```

To run a method of plugin, the string will be one of the methods of plugin and the arguments afterward are the arguments passed to the method.
```lua
Bindable:Invoke(METHOD : string, ...)
	-- If you wanted to execute plugin:OpenScript(script : LuaSourceContainer, lineNumber : number) you'd do something like
	-- Bindable:Invoke("OpenScript", workspace.script, 10)
```

If the first argument is the name of a property of the plugin, it will return that.
```lua
Bindable:Invoke(PROPERTY : string)
```