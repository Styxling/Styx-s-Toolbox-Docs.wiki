Delivers a dictionary with the position, CFrame (matching normals), and RaycastResult between the camera and the user's mouse cursor on the viewport:
```lua
{
	position : Vector3,
	cframe : CFrame,
	raycastResult : RaycastResult
}
```
This argument type will create a checkbox in your interface simply labeled "Enabled" which will control if clicking the mouse on the viewport causes the associated tool function to be run or not. Because this causes your function to be run via mouse input, the RUN button on the function's interface will not be available.

If this argument type is used, the button to access the argument value input screen will have a blue asterisk before the name to indicate that the function is run via mouse input.

## Input Types
```lua
{
	type : string,
	label : string,
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "MouseClick",
	label = "Leaf size",
}
```