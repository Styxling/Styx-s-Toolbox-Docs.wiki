Delivers an array of instances that are grabbed from the player's current selection when the function is executed. If you want users to set instances BEFORE running the function, use the [Instances argument type](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Instances-(Constructive)).

```lua
Page:Selection(Data : TypeData) -- Constructor method of Page
```

## TypeData
```lua
TypeData = {
	label : string, -- optional
	maxItems : number, -- optional; if not included, there is no limit to the number of items in the array.
	whitelist : {string}, -- optional
	blacklist : {string} -- optional
	header : any, -- optional; if set to an existing header, this element's text label will become a child of that header and be able to hidden by it
	key : string -- optional
}
```
_Note that you cannot use a whitelist and a blacklist at the same time. If both are given, only the whitelist will be used._

## Basic Example
```lua
local sel = Page:Selection({})
```

## Advanced Example
```lua
local sel = Page:Selection({
	label = "<i>Gets up to 5 parts at runtime</i>",
	maxItems = 5,
	whitelist = {"BasePart"},
	key = "BaseParts"
})
```

## label
Unlike with most other types, the label property is optional. Because there's no need for an interactive interface for this argument type, a TextLabel is created instead. If no label property is provided, the text displayed will be "Gets current selection when run." By setting the label property, you can control what text appears in the TextLabel.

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

## Methods
Uses the Basic Example as reference
```lua
sel:Hide() -- Hides the UI
sel:Show() -- Shows the UI
sel:GetValue() -> {Instance} -- Gets the current selection
sel:SetText(text : string) -- Sets the text of the label
```