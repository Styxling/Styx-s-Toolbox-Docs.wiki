Delivers a dictionary with the position, CFrame (matching normals), and RaycastResult between the camera and the user's mouse cursor on the viewport:
```lua
{
	position : Vector3,
	cframe : CFrame,
	raycastResult : RaycastResult
}
```
This argument type will create a checkbox in your interface simply labeled "Enabled" which will control if clicking the mouse on the viewport causes the associated tool function to be run or not. Because this causes your function to be run via mouse input, the RUN button on the function's interface will not be available. It is recommended that you make the MouseClick argument the first in your list of arguments so that the "Enabled" checkbox appears at the top of the list of list of arguments. For extra clarity, consider using a [Line](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Line-(Instructive)) after.

If this argument type is used, the button to access the argument value input screen will have a blue asterisk before the name to indicate that the function is run via mouse input.

Using more than one of this argument type per function (page) is not recommended.

## Input Types
```lua
{
	type : string,
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "MouseClick"
}
```