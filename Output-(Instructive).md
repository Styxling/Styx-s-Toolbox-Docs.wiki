Returns a TextLabel.

Outputs are semi-cosmetic arguments that allow for instructions, notes, or any other text of your choice to appear in your tool's interface. Unlike the Label argument type, this type sends its own TextLabel object as an argument to your functions, allowing you to change the text to provide feedback to the user without using print statements. If you rather no argument be passed while accepting the loss of the ability to edit the text, give the [Label argument type](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Label-(Instructive)) a go.

When changing the TextLabel's text, the toolbox will automatically resize the frame to fit the text.

## Input Types
```lua
{
	type : string,
	text : string, -- optional
	key : string -- optional
}
```

## Basic Example
```lua
{
	type = "Output",
	text = "I'm here to talk to you about your car's extended warranty."
}
```