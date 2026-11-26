Creates an [Enum element](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Enum-(Constructive)), setting the Enum element's "enum" input property to Enum.Material.

Delivers an Enum.Material.
(https://create.roblox.com/docs/reference/engine/datatypes/Enum)[https://create.roblox.com/docs/reference/engine/datatypes/Enum]
(https://create.roblox.com/docs/reference/engine/enums/Material)[https://create.roblox.com/docs/reference/engine/enums/Material]

```lua
Page:Material(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	default : EnumItem | string,  -- If no default value is provided, the value defaults to the first item in the table returned by Enum.Material:GetEnumItems()
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local enum = Page:Material({
	label = "Material",
	default = Enum.Material.Metal -- This can also be a string such as "SmoothPlastic"
})
```

## Methods
Uses the Basic Example as reference
```lua
enum:Hide() -- Hides the UI
enum:Show() -- Shows the UI
enum:GetValue() -> EnumItem -- Gets the current value
enum:SetValue(value : EnumItem | string) -- Sets the current value
enum:SetSortOrder(Enum.SortOrder) -- Sets the SortOrder property of the dropdown's UIListLayout
enum:SetMaxItemsDisplayed(number) -- Sets the maxItemsDisplayed property
enum:GetValueChangedSignal(_function : (EnumItem, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```