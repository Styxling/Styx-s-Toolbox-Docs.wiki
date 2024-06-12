Delivers a CFrame value.

## Input Properties
```lua
{
	type : string,
	label : string,
	default : CFrame | Vector3, -- If no default value is provided, this will default to CFrame.new(0, 0, 0)
	key : string, -- optional
	onChange : (value : boolean, label : string, metaData : {any}) -> nil, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
[onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)<br>

Unlike other number-based elements, the CFrame type cannot have its value restricted in any way. This was done for various reasons, but what's important is that you can easily create a restricted CFrame value by combining the outputs of two Vector3 elements, one for position and the other for orientation.

## Basic Example
```lua
{
	type = "CFrame",
	label = "Position",
	default = CFrame.new(0, 0, 0) -- Can also be a Vector3 value
}
```