Delivers an array of instances. Unlike the [Selection element](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Selection-(Instructive)) which retrieves whatever the user has selected when they execute a function, this element allows for instances to be selected and saved in advance.

Right clicking on the UI sets your current selection as the value. Left clicking causes the current value, if one is present, to be selected.

## Properties
```lua
{
	type : string,
	label : string,
	limits : {min : number, max : number}, -- optional; if not included, there are no constraints on the number of items in the delivered array.
	whitelist : {string}, -- optional
	blacklist : {string}, -- optional
	key : string, -- optional
	onChange : (value : boolean, label : string, metaData : {any}) -> nil, -- optional
	metaData : {any} -- optional
}
```
_Note that you cannot use a whitelist and a blacklist at the same time. If both are given, only the whitelist will be used._

## Basic Example
```lua
{
	type = "Instances",
	label = "Parts"
}
```

## limits
You can set a minimum and maximum number of items required via the limits property. Note that the user can always set zero items; it is up to your tool to handle that situation.

There are a few ways you can enter limits:
```lua
-- This would set both the minimum and maximum value to 5
limits = 5 

-- Sets both the minimum and maximum values. Both examples below do the same thing
limits = {
	min = 1,
	max = 10
}
limits = {1, 10}

-- Sets the minimum, but the maximum number of items is unbounded
limits = {min = 3}

-- Sets the maximum, and the minimum number of items is zero as you cannot have negative numbers of instances
limits = {max = 1}
```

## Whitelists and blacklists
These lists are to be filled with strings for the various ClassNames or Super Classes you want to be whitelisted/blacklisted.
```lua
whitelist = {
	"Light",
	"BasePart"
}
```
The above example would allow classes such as PointLight, SurfaceLight, Spotlight, Part, WedgePart, UnionOperation, etc to be selected.
```lua
blacklist = {
	"LuaSourceContainer",
	"Frame"
}
```
Meanwhile in this example you'd be blacklisting the classes of Script, LocalScript, ModuleScript, and Frame.

## onChange
If using the onChange property, note that it will be run any time the value changes, even if the new value is the same as the old value, unless the number of items previously was zero and the number of items currently is zero. This was done to simplify code and prevent issues with lag for large selections.

## Properties
type - The element type<br>
label - The display name of the element<br>
[limits](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Instances-(Instructive)#limits)<br>
[whitelist](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Instances-(Instructive)#whitelists-and-blacklists)<br>
[blacklist](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Instances-(Instructive)#whitelists-and-blacklists)<br>
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
[onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)<br>