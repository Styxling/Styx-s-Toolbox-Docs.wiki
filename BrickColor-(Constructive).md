Delivers a BrickColor value.

```lua
Page:BrickColor(Data : InputProperties) -- Constructor method of Page
```

## Input Properties
```lua
InputProperties = {
	label : string,
	default : BrickColor | Color3, -- Defaults to BrickColor.White(),
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional; used as one of the responses from the GetValueChangedSignal method
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local brickColor = Page:BrickColor({
	label = "Truss Color",
	default = BrickColor.new("Tr. Medi. reddish violet") -- If this is instead a Color3 value, it will get converted into the closest BrickColor value
})
```

## Methods
Uses the Basic Example as reference
```lua
brickColor:Hide() -- Hides the UI
brickColor:Show() -- Shows the UI
brickColor:GetValue() -> BrickColor -- Gets the current value
brickColor:SetValue(value : BrickColor | Color3) -- Sets the current value
brickColor:GetValueChangedSignal(_function : (BrickColor, string, {any}) -> nil) : {_function : ()} -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. This can be disconnected by using the Disconnect method on the returned table.
```