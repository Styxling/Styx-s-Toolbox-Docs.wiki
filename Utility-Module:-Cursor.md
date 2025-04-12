# Cursor

To access:
```lua
local Util = require(script:FindFirstAncestor("TOOLBOX").Utils.Cursor)
```

Creates a part that tracks mouse movement and shows the mouse's hit position through raycasting. The part can be two shapes, "ball" or "stick", with "stick" adhering to the normal of the surface it's on.

After creating a new cursor class, the SetMouse and SetActive methods are used to control if the part will appear or not. If both the mouse and active values are true, the part will appear. If either the mouse or active values are false, the part will be hidden.

```lua
function Cursor.new(Shape : "ball" | "stick", MouseEnabled : boolean, ToolActive : boolean, IgnoreWater : boolean)
	-- Creates a new cursor class.
		-- Shape: If anything other than "ball" or "stick" is provided for the shape, "ball" will be used.
		-- MouseEnabled: If the mouse is currently enabled
		-- ToolActive: If your tool is currently active
		-- IgnoreWater: If terrain water should be ignored by the hit check

function Cursor:SetMouse(value : boolean)
	-- Set if the mouse is enabled or not. If the mouse is enabled and the active value is true, the cursor will appear.

function Cursor:SetActive(value : boolean)
	-- Set if your tool is active or not. If the active value is true and the mouse is enabled, the cursor will appear.

function Cursor:SetColor(color : Color3 | BrickColor)
	-- Sets the color of the cursor.
```