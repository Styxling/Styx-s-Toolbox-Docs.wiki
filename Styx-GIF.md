You're a rather nosy one, aren't you?

![yeah, i'm judging you](https://cdn.discordapp.com/attachments/796079610932232253/1283219115904991232/tinystyx.gif?ex=66e2326e&is=66e0e0ee&hm=9707d479b77f4024d5474a2091089933630f6db016b16eaa73954e69f2b03783&)

As a reward for your efforts, here's the documentation for a hidden argument type. This type doesn't return anything and is purely cosmetic.

Displays a pixel animation of Styxling's avatar lying on their side, judging you for your life choices.

# StyxGIF (Instructive)
## Input Properties
```lua
{
	type : string,
	scaleType : Enum.ScaleType -- Defaults to Enum.ScaleType.Fit. Crop or Stretch are pretty amusing too.
	height : number, -- optional; if nil, this will default to 48
}
```

## Basic Example
```lua
{type = "StyxGIF"}
```

***

# StyxGIF (Constructive)
## Constructor
```lua
Page:StyxGIF(Data : InputProperties) -- Creates a new element class
```

## Input Properties
```lua
InputProperties = {
	label : string,
	scaleType : Enum.ScaleType -- Defaults to Enum.ScaleType.Fit. Crop or Stretch are pretty amusing too.
	height : number, -- optional; if nil, this will default to 48
	header : any, -- optional; if set to an existing header, it will become a child of that type and be able to hidden by it
	key : string -- optional
}
```

## Basic Example
```lua
local styx = Page:MakeArg("StyxGIF", {scaleType = Enum.ScaleType.Fit})
```

## Methods
Uses the Basic Example as reference
```lua
styx:Hide() -- Hides the Styx
styx:Show() -- Shows the Styx
styx:SetHeight(height : number) -- Sets the height for the container in pixels.
styx:SetValue(value : any) -- :)
```