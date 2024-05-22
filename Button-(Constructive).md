Delivers a boolean (true/false value).

```lua
Page:Boolean(Data) -- Creates a new Boolean class and UI
```

## Input Types
```lua
Data = {
    label : string,
    default : boolean,
    key : string -- optional
}
```

## Basic Example
```lua
local bool = Page:Boolean({
    label = "Activated",
    default = true
})
```

## Methods
Uses the Basic Example as reference
```lua
bool:Hide() -- Hides the UI
bool:Show() -- Shows the UI
bool:GetValue() -- Gets the current value
bool:SetValue(value : boolean) -- Sets the current value
bool:GetValueChangedSignal((boolean, string) -> nil) -- Sets up a listener that fires when the value is changed. Sends the current value and the element's label text.
```