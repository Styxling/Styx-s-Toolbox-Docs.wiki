Delivers the name of a MaterialVariant found in the current Roblox file/place or a blank string. The system will automatically add and remove buttons from the dropown selector for MaterialVariants as they're inserted/removed from MaterialService. If the currently selected variant is deleted, the system will return to the default value of "\<None\>" which returns a blank string.

```lua
Page:MaterialVariant(Data : TypeData) -- Constructor method of Page
```

## TypeData
```lua
TypeData = {
	label : string,
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any}, -- optional; used as one of the responses from the GetValueChangedSignal method
	key : string -- optional
}
```

## Basic Example
```lua
local variant = Page:MaterialVariant({
	label = "MaterialVariant"
})
```

## Methods
Uses the Basic Example as reference
```lua
variant:Hide() -- Hides the UI
variant:Show() -- Shows the UI
variant:GetValue() -> string -- Gets the current value
variant:SetValue(value : string | MaterialVariant) -- Sets the current value
variant:GetValueChangedSignal(_function : (string, string, {any}) -> nil) -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. As this is not a true listener, this cannot be disconnected.
```