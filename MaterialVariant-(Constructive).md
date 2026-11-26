Delivers the name of a MaterialVariant found in the current Roblox file/place, or a blank string. The system will automatically add and remove buttons in the dropdown selector for MaterialVariants as they're inserted/removed from MaterialService. If the currently selected variant is deleted, the system will return to the default value of "\<None\>" which returns a blank string.

```lua
Page:MaterialVariant(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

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
variant:SetSortOrder(Enum.SortOrder) -- Sets the SortOrder property of the dropdown's UIListLayout
variant:SetMaxItemsDisplayed(number) -- Sets the maxItemsDisplayed property
variant:GetValueChangedSignal(_function : (string, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```