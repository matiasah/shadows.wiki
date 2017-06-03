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
<b>Description:</b> Assigns a transform as a parent of another transform  (Makes the coordinates of a transform local to another).

<b>Transform</b> transform = <b>Transform</b>:GetParent()<br>
<b>Description:</b> Gets the parent transform of a transform.

<b>Transform</b>:SetLocalRotation(<i>number</i> Angle)<br>
<b>Description:</b> Sets the local rotation of a transform.

<i>number</i> rotation = <b>Transform</b>:GetLocalRotation()<br>
<b>Description:</b> Gets the local rotation of a transform.

<i>number</i> radians = <b>Transform</b>:GetLocalRadians()<br>
<b>Description:</b> Gets the local rotation of a transform in radians.

<b>Transform</b>:SetRotation(<i>number</i> Angle)<br>
<b>Description:</b> Sets the world rotation of the transform in degrees (use carefully when parented).

<i>number</i> rotation = <b>Transform</b>:GetRotation(<i>number</i> SumRotation)<br>
<b>Description:</b> Gets the rotation of a transform + SumRotation in degrees.

<i>number</i> radians = <b>Transform</b>:GetRadians(<i>number</i> SumRadians)<br>
<b>Description:</b> Gets the rotation of a transform + SumRadians in radians.

<b>Transform</b>:SetLocalPosition(<i>number</i> x, <i>number</i> y[, <i>number</i> z])<br>
<b>Description:</b> Sets the local position of a transform.

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>Transform</b>:GetLocalPosition()<br>
<b>Description:</b> Gets the local position of a transform.

<b>Transform</b>:SetPosition(<i>number</i> x, <i>number</i> y, <i>number</i> z)<br>
<b>Description:</b> Sets the position of a transform (use carefully when parented).

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>Transform</b>:GetPosition()<br>
<b>Description:</b> Gets the position of a transform.

<i>table</i> {x=x,y=y,z=z} = <b>Transform</b>:GetPositionVector()<br>
<b>Description:</b> Gets the position of a transform as a vector.

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>Transform</b>:ToWorld(<i>number</i> x, <i>number</i> y, <i>number</i> z)<br>
<b>Description:</b> Transforms a point to world coordinates.

<i>table</i> Points = <b>Transform</b>:ToWorldPoints(<i>table</i> Points)<br>
<b>Description:</b> Transform multiple points to world coordinates (does not support 'z' coordinate).

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>Transform</b>:ToLocal(<i>number</i> x, <i>number</i> y, <i>number</i> z)<br>
<b>Description:</b> Transforms a point to local coordinates.

<i>number</i> rotation = <b>Transform</b>:ToWorldAngle(<i>number</i> Angle)<br>
<b>Description:</b> Transform a local angle to world.

<i>number</i> rotation = <b>Transform</b>:ToLocalAngle(<i>number</i> Angle)<br>
<b>Description:</b> Transform a world angle to local.