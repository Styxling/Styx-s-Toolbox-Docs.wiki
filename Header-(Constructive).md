Headers are cosmetic elements that allow a visual degree of organization. Much like how the properties window of Roblox Studio has sections (Data, Tags, Attributes, etc) these headers are expanded by default but, when collapsed make all arguments between themselves and the next header vanish. Like other cosmetic elements, headers don't pass anything to the parent page's associated function.

```lua
Page:Header(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it. Unlike in the Instructive Method of UI building, headers in the Constructive Method can be nested
	expanded : boolean, -- optional; if set to false, the header will have its children elements hidden by default. Default value is true
	metaData : {any} -- optional
}
```
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local example_header = Page:Header({
	label = "Properties"
})
```
To set another element's header as the example header above, simply use the header property:
```lua
local color = Page:Color({
	label = "Color3",
	header = example_header
})
```

## Methods
Uses the Basic Example as reference
```lua
-- Actions
header:Hide() -- Hides the header and its children
header:Show() -- Shows the header and its children
header:Collapse() -- Collapses the header (hiding child elements)
header:Expand() -- Expands the header (showing child elements that are not individually hidden)
header:GetText() -> string -- Gets the current text on the header
header:SetText(value : string) -- Sets the header's text

-- Listeners
header:OnExpandChanged(_function : (boolean) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires whenever the element is expanded or collapsed. Passes along a boolean that is true if the element is expanded and false if the element is collapsed.
header:GetValueChangedSignal(_function : (string, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the header's text is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```