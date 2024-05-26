Labels are cosmetic arguments that allow for instructions, notes, or any other text of your choice to appear in your tool's interface. Unlike most other argument types, labels don't return anything and thus don't pass an argument to the tool. If you want a label that passes on its TextLabel as an argument to allow your tool to edit the text post-creation, use an [Output argument type](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Output-(Instructive)).

## Input Types
```lua
{
	type : string,
	text : string
}
```

## Basic Example
```lua
{
	type = "Label",
	text = "I'm here to talk to you about your car's extended warranty."
}
```