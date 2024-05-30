_Also known as a Dropdown; either name can be used for the constructor._

Delivers a dictionary:
```lua
{
	Value : string,
	Id : number
}
```
Value is equal to a string from the provided values property while Id is that string's placement in said table.

```lua
Page:Dropdown(Data : TypeData) -- Constructor method of Page
-- or
Page:CustomEnum(Data : TypeData) -- Constructor method of Page
```

## TypeData
```lua
TypeData = {
	label : string,
	values : {string},
	default : string | number, -- If no default value is provided, the value defaults to the first item in the values table.
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any}, -- optional; used as one of the responses from the GetValueChangedSignal method
	key : string -- optional
}
```

## Basic Example
```lua
local dropdown = Page:Dropdown({
	label = "Direction",
	values = {"North", "South", "East", "West"},
	default = "North" -- This can either be a string from the values above or a number describing the default value's position in the values table.
})
```

## Methods
Uses the Basic Example as reference
```lua
dropdown:Hide() -- Hides the UI
dropdown:Show() -- Shows the UI
dropdown:GetValue() -> {Value : string, Id : number} -- Gets the current value
dropdown:SetValue(value : string | number) -- Sets the current value
dropdown:GetValueChangedSignal(_function : ({Value : string, Id : number}, string, {any}) -> nil) -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. As this is not a true listener, this cannot be disconnected.
```