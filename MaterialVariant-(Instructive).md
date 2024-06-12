Delivers the name of a MaterialVariant found in the current Roblox file/place or a blank string. The system will automatically add and remove buttons from the dropown selector for MaterialVariants as they're inserted/removed from MaterialService. If the currently selected variant is deleted, the system will return to the default value of "\<None\>" which returns a blank string.

## Input Types
```lua
{
	type : string,
	label : string,
	key : string, -- optional
	onChange : (value : boolean, label : string, metaData : {any}) -> nil, -- optional
	metaData : {any} -- optional
}
```

## Basic Example
```lua
{
	type = "MaterialVariant",
}
```

## Properties
type - The element type<br>
label - The display name of the element<br>
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
[onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)<br>