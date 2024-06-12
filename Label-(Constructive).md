Labels are cosmetic elements that allow for instructions, notes, or any other text of your choice to appear in your tool's interface. Like other cosmetic elements, labels don't pass anything to the parent page's associated function. You can, however, get and set the text from the object post-creation via its GetText and SetText methods.

```lua
Page:Label(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	text : string,
	minHeight : number, -- optional
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	metaData : {any} -- optional
}
```
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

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
label:GetText() : string -- Gets the current text of the label
label:SetText(value : string) -- Sets the label's text
label:GetValueChangedSignal(_function : (string, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the label's text is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```