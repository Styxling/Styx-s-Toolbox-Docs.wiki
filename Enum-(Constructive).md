Returns an EnumItem.

Creates a dropdown UI containing all EnumItems in a given Enum type. If you wish to constrict the options, consider using a Dropdown argument type and then converting the return value into an EnumItem.

```lua
Page:Enum(Data : TypeData) -- Constructor method of Page
```

## TypeData
```lua
TypeData = {
	label : string,
	enum : Enum,
	default : EnumItem | string,  -- If no default value is provided, the value defaults to the first item in the table returned by the GetEnumItems() method of Enum types.
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any}, -- optional; used as one of the responses from the GetValueChangedSignal method
	key : string -- optional
}
```

## Basic Example
```lua
local enum = Page:Enum({
	label = "Direction",
	enum = Enum.RejectCharacterDeletions, -- This has the items "Enabled", "Disabled", and "Default"
	default = "Disabled" -- This can also be an enum value such as Enum.RejectCharacterDeletions.Enabled.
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