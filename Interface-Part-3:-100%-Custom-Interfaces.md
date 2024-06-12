If you choose to use your own interface, it's extremely simple to do! Simply name it "Interface" and place it inside your tool's module. Also make sure your tool references it in the code, as it will be getting moved to a new location.

If your addon tools need access to the plugin object, you can access it like so:
```lua
local plugin = script:FindFirstAncestorWhichIsA("Plugin")
```