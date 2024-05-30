Labels are cosmetic arguments that allow for instructions, notes, or any other text of your choice to appear in your tool's interface. Unlike most other argument types, labels don't return anything and thus don't pass an argument to the tool. You can, however, get and set the text from the object post-creation via its GetText and SetText methods.

```lua
Page:Label(Data : TypeData) -- Constructor method of Page
```

## TypeData
```lua
TypeData = {
	text : string,
	minHeight : number, -- optional
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any} -- optional; used as one of the responses from the GetValueChangedSignal method
}
```

## Basic Example
```lua
local label = Page:Label({
	text = "I'm here to talk to you about your car's extended warranty."
})
```

## minHeight
Decides the minimum height, in pixels, that the label's TextLabel object can be. The TextLabel will be resized according to the contents within it, but this value allows you to set an absolute minimum size. Cannot be lower than 0.

## Methods
Uses the Basic Example as reference
```lua
label:Hide() -- Hides the UI
label:Show() -- Shows the UI
label:GetText() -> string -- Gets the current text of the label
label:SetText(value : string) -- Sets the label's text
label:GetValueChangedSignal(_function : (string, string, {any}) -> nil) -- Sets up a custom listener that fires when the label's text is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element. As this is not a true listener, this cannot be disconnected.
```