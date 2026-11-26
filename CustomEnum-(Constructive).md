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
Page:Dropdown(Data : InputProperties) -- Returns an element class
-- or
Page:CustomEnum(Data : InputProperties) -- Returns an element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	values : {string},
	default : string | number, -- If no default value is provided, the value defaults to the first item in the values table.
	sortOrder : Enum.SortOrder, -- optional; Defines if the order of the values will be displayed as they are in the table or in alphabetical order. Defaults to Enum.SortOrder.Name
	maxItemsDisplayed : number, -- optional; Maximum number of items displayed in the dropdown menu at one time, clamped between 2 and 7. Having fewer items than this will still result in a smaller dropdown menu, and having more will cause the dropdown menu to be scroll-able.
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional; used as one of the responses from the GetValueChangedSignal method
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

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
dropdown:SetSortOrder(Enum.SortOrder) -- Sets the SortOrder property of the dropdown's UIListLayout
dropdown:SetMaxItemsDisplayed(number) -- Sets the maxItemsDisplayed property
dropdown:GetValueChangedSignal(_function : ({Value : string, Id : number}, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the value is changed. Sends the new value, the element's label text, and the metadata table if one exists for the element.
```