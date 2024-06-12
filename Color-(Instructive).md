Delivers a Color3.

## Input Properties
```lua
{
	type : string,
	label : string,
	default : Color3 | BrickColor, -- If no default value is provided, the value defaults to Color3.new(1, 1, 1)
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
	type = "Color", -- This can also be "Color3" if you really want it to be
	label = "Paint Color",
	default = Color3.new(1, 0, 0)
}
```