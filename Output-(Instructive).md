Returns a TextLabel.

Outputs are semi-cosmetic elements that allow for instructions, notes, or any other text of your choice to appear in your tool's interface. Unlike the Label element, this element passes its own TextLabel object as an argument to the parent page's associated function, allowing you to change the text to provide feedback to the user without using print statements. If you rather no argument be passed while accepting the loss of the ability to edit the text, give the [Label argument type](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Label-(Instructive)) a go.

When changing the TextLabel's text, the toolbox will automatically resize the frame to fit the text.

## Input Types
```lua
{
	type : string,
	text : string, -- optional
	key : string, -- optional
	onChange : (value : boolean, label : string, metaData : {any}) -> nil, -- optional
	metaData : {any} -- optional
}
```
[key](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#keys)<br>
[onChange](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#onchange)<br>
[metaData](https://github.com/Styxling/Styx-s-Toolbox-Docs/wiki/Interface-Part-1:-Toolbox-builds-it-(Instructive-Method)#metadata)<br>
```

## Basic Example
```lua
{
	type = "Output",
	text = "<i>I'm here to talk to you about your car's extended warranty.</i>" -- You can use rich text tags if you want!
}
```