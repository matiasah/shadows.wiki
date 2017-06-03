# The 'BodyTransform' Object
## Functions
<b>BodyTransform</b> transform = <b>LightWorld</b>:TrackBody([Body](https://www.love2d.org/wiki/Body) Body)<br>
<b>Description:</b> Creates a transform that follows a body's position.
```lua
local World = love.physics.newWorld()
local Body = love.physics.newBody(newWorld)

local newLightWorld = LightWorld:new()
local newBodyTransform = newLightWorld:TrackBody(Body)
```

## Methods
<b>BodyTransform</b>:SetDestroyAttachments(<i>boolean</i> DestroyAttachments)<br>
<b>Description:</b> Set to destroy attachments (lights/shapes/bodies/rooms/stars/etc) once removed.

<i>boolean</i> DestroyAttachments = <b>BodyTransform</b>:GetDestroyAttachments()<br>
<b>Description:</b> Gets the destroy attachments flag.

<b>BodyTransform</b>:SetFollowPosition(<i>boolean</i> FollowPosition)<br>
<b>Description:</b> Sets the flag to follow the position of the body.

<i>boolean</i> FollowPosition = <b>BodyTransform</b>:GetFollowPosition()<br>
<b>Description:</b> Gets the flag to follow the position of the body.

<b>BodyTransform</b>:SetFollowRotation(<i>boolean</i> FollowRotation)<br>
<b>Description:</b> Sets the flag to follow the rotation of the body.

<i>boolean</i> FollowRotation = <b>BodyTransform</b>:GetFollowRotation()<br>
<b>Description:</b> Gets the flag to follow the rotation of the body.