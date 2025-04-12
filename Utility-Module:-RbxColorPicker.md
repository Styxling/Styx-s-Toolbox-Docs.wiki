# RbxColorPicker

To access:
```lua
local Util = require(script:FindFirstAncestor("TOOLBOX").Utils.RbxColorPicker)
```

This is a custom-made color picker designed to be as similar as possible to Roblox's but with a few extra bells and whistles.

Unlike the standard color picker, this one includes BrickColors, both the standard selection and the complete list of all BrickColors. It also shows you the new color compared to the old color and it shows you the closest BrickColor to whatever color value you have input. The only function missing is the "pick from screen" button.

```lua
function RbxColorPicker.new(NAME : string)
	-- Creates a new RbxColorPicker class and widget. Each class must have a unique name, but this can work to your benefit.
	-- If the name submitted is already in use, the class using that name will be returned, easily allowing many scripts to use the same picker.
	-- If you wish to use the same class as the toolbox, the name is "Main"

function RbxColorPicker:open(COLOR : Color3 | BrickColor, FUNCTION : (Color3) -> nil)
	-- The COLOR argument is what the picker should set as the "starting" color.
	-- If the COLOR argument is a color, the RGB/HSV picker will be opened. If it's a BrickColor, the BrickColor menu will be opened.
	-- Whenever the picker's color is changed, the FUNCTION is executed with the new color being passed along. Remember that BrickColor.new(Color3) can be used to generate BrickColor values!
	-- If the color picker is closed, the cancel button is hit, or another script runs the open method, the FUNCTION will be run one last time with the "starting" color being sent along.

function RbxColorPicker:close()
	-- Closes the picker. See the last comment under the open method to learn more.

function RbxColorPicker:setColor(color : Color3 | BrickColor)
	-- Sets the current color. Note that this will run the FUNCTION set by the open method.
```