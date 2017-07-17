# NormalShadow
## Importing
```lua
local NormalShadow = require("shadows.ShadowShapes.NormalShadow")
```
## Functions
<b>NormalShadow</b> normalShadow = NormalShadow:new([[Body]] Body, [Image](https://www.love2d.org/wiki/Image) Texture[, <i>number</i> Width, <i>number</i> Height])<br>
<b>Description:</b> Creates a normal map shadow object.
```lua
local newLightWorld = LightWorld:new()
local newBody = Body:new(newLightWorld)
local newTexture = love.graphics.newImage("normalTexture.png")
local newNormalShadow = NormalShadow:new(newBody, newTexture)
```

## Methods
<b>NormalShadow</b>:SetPosition(<i>number</i> x, <i>number</i> y, <i>number</i> z)<br>
<b>Description:</b> Sets the position of the camera on the light world, the 'Z' parameter is for scaling.

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>NormalShadow</b>:GetPosition()<br>
<b>Description:</b> Gets the actual position of the camera on the light world.

<b>NormalShadow</b>:Remove()<br>
<b>Description:</b> Removes the normal map.