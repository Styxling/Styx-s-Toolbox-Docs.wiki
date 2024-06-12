Delivers a BrickColor value.

## Input Properties
```lua
{
	type : string,
	label : string,
	default : BrickColor | Color3, -- Defaults to BrickColor.White()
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
	type = "BrickColor",
	label = "Truss Color",
	default = BrickColor.new("Tr. Medi. reddish violet") -- If this is instead a Color3 value, it will get converted into the closest BrickColor value
}
```