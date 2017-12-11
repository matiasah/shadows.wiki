# NormalShadow
![](https://camo.githubusercontent.com/2561c23ccadec1913f884311b6c02a3e3b13df48/687474703a2f2f692e696d6775722e636f6d2f44465662616e4b2e706e67)
![](https://i.imgur.com/bCA6Tlc.png)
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

[Image](https://www.love2d.org/wiki/Image) Texture = <b>NormalShadow</b>:GetTexture()<br>
<b>Description:</b> Gets the texture of the normal map shadow object.

<b>NormalShadow</b>:SetTexture([Image](https://www.love2d.org/wiki/Image) Texture)<br>
<b>Description:</b> Sets the texture of the normal map shadow object.

<b>NormalShadow</b>:Remove()<br>
<b>Description:</b> Removes the normal map.