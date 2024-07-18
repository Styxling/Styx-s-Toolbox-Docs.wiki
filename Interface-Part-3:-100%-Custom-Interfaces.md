If you choose to use your own interface, it's extremely simple to do! Simply name the top-level object of your UI "Interface" and place it inside your tool's module. Also make sure your tool references it in the code, as the interface will be getting parented to a new location.

If your addon tools need access to the plugin object, you can access it like so:
```lua
local plugin = script:FindFirstAncestorWhichIsA("Plugin")
```

# Using A Widget
If you'd rather your tool have its own widget, the creation process includes a single other step: Create an boolean attribute named "UseWidget" on the top-level UI object you've named "Interface" and set it to true. Note that if multiple tools that use the mouse are open, mouse inputs will be detected by both tools. Therefor, it is recommended that you only use independent widgets for tools that do not rely on mouse inputs.

# Next Steps
You may want to pass on by the [Utility Modules](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Utility-Modules) page, but otherwise you should be ready to [test your tool](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Testing-&-Publishing).