If you choose to use your own interface, it's extremely simple to do! Simply name the top-level object "Interface" and place it inside your tool's module. Also make sure your tool references it in the code, as the interface will be getting parented to a new location.

If your addon tools need access to the plugin object, you can access it like so:
```lua
local plugin = script:FindFirstAncestorWhichIsA("Plugin")
```