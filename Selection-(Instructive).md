Delivers an array of instances that are grabbed from the player's current selection when the parent page's associated function is executed. If you want users to set instances BEFORE running the parent page's associated function, use the [Instances element](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Instances-(Instructive)).

## Input Properties
```lua
{
	type : string,
	label : string, -- optional
	maxItems : number, -- optional; if not included, there is no limit to the number of items in the delivered array.
	whitelist : {string}, -- optional
	blacklist : {string}, -- optional
	key : string -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
Note that you cannot use a whitelist and a blacklist at the same time. If both are given, only the whitelist will be used.

## Basic Example
```lua
{
	type = "Selection"
}
```

## label
Unlike with most other types, the label property is optional. Because there's no need for an interactive interface for this element, a TextLabel is created instead. If no label property is provided, the text displayed will be "_Gets current selection when run._" By setting the label property, you can control what text appears in the TextLabel.

## maxItems
Allows you to set the maximum number of items in the delivered table. As there is no option for setting a minimum number of items, it is on your tool to handle such cases.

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