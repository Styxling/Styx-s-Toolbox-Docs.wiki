Delivers a Color3 value.

```lua
Page:Color(Data : TypeData) -- Constructor method of Page
```
_For the sake of preventing headaches for those like me whose instincts often make them type Color3 when they don't need to, Page:Color3() is an alias of this constructor._

## TypeData
```lua
TypeData = {
	label : string,
	default : Color3 | BrickColor, -- If no default value is provided, this will default to Color3.new(1, 1, 1)
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any}, -- optional; used as one of the responses from the GetValueChangedSignal method
	key : string -- optional
}
```

## Basic Example
```lua
local color = Page:Color({
	label = "Paint Color",
	default = Color3.fromRGB(0, 85, 255) -- Can also be a BrickColor value
})
```

## Methods
Uses the Basic Example as reference
```lua
color:Hide() -- Hides the UI
color:Show() -- Shows the UI
color:GetValue() -> Color3 -- Gets the current value
color:SetValue(value : Color3) -- Sets the current value
color:GetValueChangedSignal(_function : (Color3, string, {any}) -> nil) -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. As this is not a true listener, this cannot be disconnected.
```