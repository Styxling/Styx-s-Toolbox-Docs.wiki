Delivers an array of instances. Unlike the [Selection argument type](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Selection-(Instructive)) which retrieves whatever the user has selected when they execute a function, this argument type allows for instances to be selected and saved in advance.

Right clicking on the UI sets your current selection as the value. Left clicking causes the current value, if one is present, to be selected.

## Input Types
```lua
{
	type : string,
	label : string,
	maxItems : number, -- optional; if not included, there is no limit to the number of items in the array.
	whitelist : {string}, -- optional
	blacklist : {string} -- optional
}
```
Note that you cannot use a whitelist and a blacklist at the same time. If both are given, only the whitelist will be used.

## Basic Example
```lua
{
	type = "Instances",
	label = "Parts"
}
```

## maxItems
This property allows you to set a maximum number of items that will be accepted at any given time. Note that this does not mean you can simply add on to the existing list of items saved; any time you set the items by clicking on the right side of the UI you will overwrite the list of items completely.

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