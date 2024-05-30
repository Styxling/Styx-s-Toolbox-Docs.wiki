Creates an [Enum argument type](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Enum-(Constructive)), setting the Enum argument type's "enum" property to Enum.Material.

Delivers a Material (EnumItem).

```lua
Page:Material(Data : TypeData) -- Constructor method of Page
```

## TypeData
```lua
TypeData = {
	label : string,
	default : EnumItem | string,  -- If no default value is provided, the value defaults to the first item in the table returned by Enum.Material:GetEnumItems()
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any}, -- optional; used as one of the responses from the GetValueChangedSignal method
	key : string -- optional
}
```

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
enum:GetValueChangedSignal(_function : (EnumItem, string, {any}) -> nil) -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. As this is not a true listener, this cannot be disconnected.
```