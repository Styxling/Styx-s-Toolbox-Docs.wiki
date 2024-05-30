Headers are cosmetic arguments that allow a visual degree of organization. Much like how the properties window of Roblox Studio has sections (Data, Tags, Attributes, etc) these headers are expanded by default but, when collapsed make all arguments between themselves and the next header vanish. Unlike most other argument types, headers don't return anything and thus don't pass an argument to the tool.

```lua
Page:Header(Data : TypeData) -- Constructor method of Page
```

## TypeData
```lua
TypeData = {
	label : string,
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it. Unlike in the Instructive Method of UI building, headers in the Constructive Method can be nested
	metaData : {any} -- optional; used as one of the responses from the GetValueChangedSignal method
}
```

## Basic Example
```lua
local header = Page:Header({
	label = "Properties"
})
```

## Methods
Uses the Basic Example as reference
```lua
header:Hide() -- Hides the header and its children
header:Show() -- Shows the header and its children
header:GetText() -> string -- Gets the current text on the header
header:SetText(value : string) -- Sets the header's text
header:GetValueChangedSignal(_function : (string, string, {any}) -> nil) -- Sets up a custom listener that fires when the header's text is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. As this is not a true listener, this cannot be disconnected.
```