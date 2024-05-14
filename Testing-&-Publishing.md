# Testing Your Tool
Before you save your tool as a local plugin or publish it for all to see, you'll want to make sure it works properly.

The toolbox allows for temporary tools and util modules to be added from the settings menu. First select your util modules and hit the "Add Temporary Util" button. Select your tool and hit the "Add Temporary Tool" button. If a temporary util/tool of the same name has already been created, it will be overwritten.

<b>Note that overwriting an existing temp tool will cause memory leaks. These can be resolved by restarting studio.</b>

With your temporary tool added, go back to the toolbox's main menu. You'll find the temporary tool listed with [TEMP] at the start of its name.

# Publishing Tools
Time to publish! You can upload your plugin to Roblox as a plugin or save it as a local plugin.

If you decide to publish your tool(s) as a plugin for others to use, you should make sure to provide a link to the toolbox somewhere and, perhaps, note in the asset name that it's made for use in Styx's Toolbox; It's entirely up to you. Note that, because the toolbox allows users to open tool modules from the UI, your code WILL be easily visible to anyone who uses your plugin.

Note that the toolbox can only have one tool per name, so it is recommended that you choose a unique name. If the toolbox finds a conflict, it will start by placing the creator's name, if one has been set, at the start of the new tool's name (EX: "Styxling's Part-To-Part") and, if that fails, it will simply add a number a la how Windows handles duplicate file names.