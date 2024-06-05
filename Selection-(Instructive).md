Delivers an array of instances that are grabbed from the player's current selection when the function is executed. If you want users to set instances BEFORE running the function, use the [Instances argument type](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Instances-(Instructive)).

## Input Types
```lua
{
	type : string,
	label : string, -- optional
	limits : number, -- optional; if not included, there is no limit to the number of items in the delivered array.
	whitelist : {string}, -- optional
	blacklist : {string} -- optional
}
```
Note that you cannot use a whitelist and a blacklist at the same time. If both are given, only the whitelist will be used.

## Basic Example
```lua
{
	type = "Selection"
}
```

## label
Unlike with most other types, the label property is optional. Because there's no need for an interactive interface for this argument type, a TextLabel is created instead. If no label property is provided, the text displayed will be "_Gets current selection when run._" By setting the label property, you can control what text appears in the TextLabel.

## limits
This property allows you to set a maximum number of items that will be added to the return value. A minimum value cannot be set; it is up to your tool to handle cases where there are not enough valid instances selected.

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