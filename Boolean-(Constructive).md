Delivers a boolean (true/false value).

```lua
Page:Boolean(Data : TypeData) -- Constructor method of Page
```

## TypeData
```lua
TypeData = {
	label : string,
	default : boolean, -- Defaults to false
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any}, -- optional; used as one of the responses from the GetValueChangedSignal method
	key : string -- optional
}
```

## Basic Example
```lua
local bool = Page:Boolean({
	label = "Activated",
	default = true
})
```

## Methods
Uses the Basic Example as reference
```lua
bool:Hide() -- Hides the UI
bool:Show() -- Shows the UI
bool:GetValue() -> boolean -- Gets the current value
bool:SetValue(value : boolean) -- Sets the current value
bool:GetValueChangedSignal(_function : (boolean, string, {any}) -> nil) -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. As this is not a true listener, this cannot be disconnected.
```