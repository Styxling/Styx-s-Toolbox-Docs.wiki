# MaterialSync

To access:
```lua
local Util = require(script:FindFirstAncestor("TOOLBOX").Utils.MaterialSync)
```

Allows Material and MaterialVariant elements to correct each other when changed. If the MaterialVariant element is updated, the Material element will have its value changed to match the MaterialVariant object's base material. If the Material element is updated, the MaterialVariant object will have its value reset if the MaterialVariant's base material is different from the Material element's output.

```lua
function MaterialSync.new(MaterialElement, MaterialVariantElement)
	-- Creates a new MaterialSync class.
	-- MaterialElement must be a Material element or an Enum element with its enum property set to Enum.Material
	-- MaterialVariantElement must be a MaterialVariant element
	-- Automatically syncs the MaterialElement's output based on the MaterialVariantElement's output

function MaterialSync:Disable()
	-- Disables the main function of this class; updating one element will no longer update the other.
	-- While the class is disabled, you can still use the SyncFromMaterial and SyncFromVariant methods below.

function MaterialSync:Enable()
	-- Enables the main function of this class; updating one element will once again update the other.
	-- Automatically syncs the MaterialElement's output based on the MaterialVariantElement's output

function MaterialSync:SyncFromMaterial()
	-- Forces a sync to happen based on the value of the Material element.

function MaterialSync:SyncFromVariant()
	-- Forces a sync to happen based on the value of the MaterialVariant element.

```