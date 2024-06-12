Returns an EnumItem.

Creates a dropdown UI containing all EnumItems in a given Enum type. If you wish to constrict the options, consider using a Dropdown element and then converting the return value into an EnumItem.

```lua
Page:Enum(Data : InputProperties) -- Returns an enum element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	enum : Enum,
	default : EnumItem | string,  -- If no default value is provided, the value defaults to the first item in the table returned by the GetEnumItems() method of Enum types.
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional; used as one of the responses from the GetValueChangedSignal method
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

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
enum:GetValueChangedSignal(_function : (EnumItem, string, {any}) -> nil) : {_function : ()} -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. This can be disconnected by using the Disconnect method on the returned table.
```