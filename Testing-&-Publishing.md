# Testing Your Tool
Before you save your tool as a local plugin or publish it for all to see, you'll want to make sure it works properly.

The toolbox allows for temporary tools and util modules to be added from the settings menu. First select your util modules and hit the "Add Temporary Util" button. Select your tool and hit the "Add Temporary Tool" button. If a temporary util/tool of the same name has already been created, you must delete the old util/tool from the settings menu.

With your temporary tool added, go back to the toolbox's main menu. You'll find the temporary tool listed with the other tools.

## DoBeforeToolboxDestroys
When destroying a test tool, the toolbox doesn't account for instances created by the tool that aren't inside the tool's known interface or the tool's module. To ensure all items are destroyed, events are disconnected, and loops are ended, you can add a function named "DoBeforeToolboxDestroys" to your tool's return table.
```lua
function tool.DoBeforeToolboxDestroys()
-- Your custom cleanup code
end
```
When a temporary tool is destroyed, it will run this function before it goes through the rest of its removal routine.

# Publishing Tools
Time to publish! You can upload your addon to Roblox as a plugin or save it as a local plugin. Upon publishing/saving your addon, its contents automatically be added to the toolbox. _If you don't know how to publish a plugin, [here's a link to the official Roblox guide on it!](https://create.roblox.com/docs/studio/plugins)_

If you decide to publish your tool(s) as a plugin for others to use, you should make sure to provide a link to the toolbox somewhere and, perhaps, note in the asset name that it's made for use in Styx's Toolbox; It's entirely up to you.