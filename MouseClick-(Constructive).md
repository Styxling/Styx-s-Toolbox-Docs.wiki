Delivers a dictionary with the position, CFrame (matching normals), and RaycastResult between the camera and the user's mouse cursor on the viewport:
```lua
{
	position : Vector3,
	cframe : CFrame,
	raycastResult : RaycastResult
}
```

```lua
Page:MouseClick(Data : InputProperties) -- Returns an element class
```

This element creates a boolean element on your page labeled "Mouse Enabled" which will control if clicking the mouse on the viewport causes the associated tool function to be run or not. Because this causes your function to be run via mouse input, the RUN button on the function's interface will be hidden. It is recommended that you make the MouseClick element the first in your list of elements so that the "Enabled" checkbox appears at the top of the page. For extra clarity, consider using a [Line](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Line-(Instructive)) after.

If this element is used, the button to access the element's parent page will have a blue asterisk before the name to indicate that the page's associated function is run via mouse input.

Using more than one of this element per page is not recommended and will cause the toolbox to squawk at you.\*

## Input Properties
```lua
InputProperties = {
	label : string,
	header : any, -- optional; if set to an existing header, this element will become a child of that header and be able to hidden by it
	key : string, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#keys)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-2:-Toolbox-makes-it-(Constructive-Method)#metadata)<br>

## Basic Example
```lua
local mouse = Page:MouseClick({}) -- A blank table isn't required if you have no properties you want to set, but it is good practice to have one anyway.
```

## Methods
Uses the Basic Example as reference
```lua
mouse:Hide() -- Hides the UI
mouse:Show() -- Shows the UI
mouse:GetValue() -> {position : Vector3, cframe : CFrame, raycastResult : RaycastResult} -- Gets the position and CFrame of where the mouse is hitting in the viewport, along with a raycastResult instance from the calculations. This method will return nil if the user has disabled the mouse click detector via the UI.
mouse:GetValueIgnoreEnabled() -> {position : Vector3, cframe : CFrame, raycastResult : RaycastResult} -- The same as the GetValue method but this ignores if the user has disabled the mouse click detector or not; it will always return a result.
mouse:SetEnabled(value : boolean) -- Sets if the mouse click detector is enabled or disabled.
mouse:GetValueChangedSignal(_function : (boolean, string, {any}) -> nil) : RBXScriptConnection -- Sets up a custom listener that fires when the enabled status of the mouse click detector is changed. Sends the new enabled value, the element's label text, and the metadata table if one exists for the element.
```

*_It will put out a warning in the Roblox Studio output box._