You're a rather nosy one, aren't you?

![yeah, i'm judging you](https://lh3.googleusercontent.com/u/0/drive-viewer/AKGpihYwHN9ENqAms2EXHQGcOwlli9f1BQE6UesfOc4f4jB5IagUd_9cPWAwk8HXMg3-qud147V2Gw1u1mCeF-IBQnHBMgQ7IEmB-Q=w1163-h953)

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