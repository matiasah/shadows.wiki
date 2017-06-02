# The 'Transform' Object
## Importing
```lua
local Transform = require("shadows.Transform")
```

## Functions
<b>Transform</b> transform = <b>Transform</b>:new()<br>
<b>Description:</b> Creates a transform.
```lua
local transform = Transform:new()
```

## Methods
<b>Transform</b>:SetParent(<b>Transform</b> transform)<br>
<b>Description:</b> Makes the coordinate system of a transform local to another.

<b>Transform</b> transform = <b>Transform</b>:GetParent()<br>
<b>Description:</b> Returns the parent transform.

<b>Transform</b>:SetLocalRotation(<i>number</i> Rotation)</br>
<b>Description:</b> Sets the local rotation of the transform in degrees.

<i>number</i> rotation = <b>Transform</b>:GetLocalRotation()</br>
<b>Description:</b> Returns the local rotation of the transform in degrees.

<i>number</i> radians = <b>Transform</b>:GetLocalRadians()<br>
<b>Description:</b> Returns the local rotation of the transform in radians.