Delivers a boolean (true/false value).

```lua
Page:Boolean(Data : InputProperties) -- Constructor method of Page
```

## Input Properties
```lua
InputProperties = {
	label : string,
	default : boolean, -- Defaults to false
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any}, -- optional; used as one of the responses from the GetValueChangedSignal method
	key : string, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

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
bool:GetValueChangedSignal(_function : (boolean, string, {any}) -> nil) -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metaData table if one exists for the element. As this is not a true listener, this cannot be disconnected.
```