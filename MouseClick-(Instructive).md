Delivers a dictionary with the position, CFrame (matching normals), and RaycastResult between the camera and the user's mouse cursor on the viewport:
```lua
{
	position : Vector3,
	cframe : CFrame,
	raycastResult : RaycastResult
}
```
This element will create a checkbox in your interface labeled "Mouse Enabled" which will control if clicking the mouse on the viewport causes the associated tool function to be run or not. Because this causes your function to be run via mouse input, the RUN button on the function's interface will be hidden. It is recommended that you make the MouseClick argument the first in your list of arguments so that the "Enabled" checkbox appears at the top of the list of list of arguments. For extra clarity, consider using a [Line](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Line-(Instructive)) after.

If this element is used, the button to access the element's parent page will have a blue asterisk before the name to indicate that the page's associated function is run via mouse input.

Using more than one of this element per function (page) is not recommended and will cause the toolbox to squawk at you.\*

## Input Properties
```lua
{
	type : string,
	key : string, -- optional
	onChange : (value : boolean, label : string, metaData : {any}) -> nil, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
[onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)<br>

## Basic Example
```lua
{
	type = "MouseClick"
}
```

## onChange
When the enabled status of the mouse is updated via the checkbox, the onChange function will be executed.

\**It will put out a warning in the Roblox Studio output box.*