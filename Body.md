# The 'Body' Object
## Importing
```lua
local Body = require("shadows.Body")
```

## Functions
<b>Body</b> Body = <b>Body</b>:new(<b>World</b> World)<br>
<b>Description:</b> Creates a body.
```lua
local World = World:new()		-- Create a new world
local newBody = Body:new(World)		-- Add a body to this world
```

## Methods
<b>Body</b>:TrackPhysics([Body](https://love2d.org/wiki/Body) Body)<br>
<b>Description:</b> Associates a body with a physics body.

[Body](https://love2d.org/wiki/Body) Body = <b>Body</b>:GetTrackedPhysics()<br>
<b>Description</b> Returns the physics body associated with the body.

<b>Body</b>:SetAngle(<i>number</i> Angle)<br>
<b>Description:</b> Changes the angle of the body.

<i>number</i> Angle = <b>Body</b>:GetAngle()<br>
<b>Description:</b> Gets the angles of the body.

<b>Body</b>:SetPosition(<i>number</i> x, <i>number</i> y, <i>number</i> z)<br>
<b>Description:</b> Sets the position of the body.

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>Body</b>:GetPosition()<br>
<b>Description:</b> Gets the position of the body.

<b>Body</b>:Remove()<br>
<b>Description:</b> Removes a body.

[Transform](https://github.com/matiasah/shadows/wiki/Transform) transform = <b>Body</b>:GetTransform()<br>
<b>Description:</b> Gets the transform associated with the body.