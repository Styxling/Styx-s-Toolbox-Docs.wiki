# ColorSync

To access:
```lua
local Util = require(script:FindFirstAncestor("TOOLBOX").Utils.ColorSync)
```

Allows Color and BrickColor elements to correct each other when changed.

```lua
function ColorSync.new(ColorElement, BrickColorElement)
	-- Creates a new ColorSync class.
	-- ColorElement must be a Color element
	-- BrickColorElement must be a BrickColor element
	-- Automatically syncs the ColorElement's output based on the BrickColorElement's output

function ColorSync:Disable()
	-- Disables the main function of this class; updating one element will no longer update the other.
	-- While the class is disabled, you can still use the SyncFromColor and SyncFromBrickColor methods below.

function ColorSync:Enable()
	-- Enables the main function of this class; updating one element will once again update the other.
	-- Automatically syncs the ColorElement's output based on the BrickColorElement's output

function ColorSync:SyncFromColor()
	-- Forces a sync to happen based on the value of the Color element.

function ColorSync:SyncFromBrickColor()
	-- Forces a sync to happen based on the value of the BrickColor element.

```