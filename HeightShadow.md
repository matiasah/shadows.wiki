# HeightShadow
![](https://camo.githubusercontent.com/0edfd0832e04834d21236be39b307b5f3827868e/687474703a2f2f692e696d6775722e636f6d2f4f334a7a3839752e706e67)
![](https://i.imgur.com/rQiGErw.png)
## Importing
```lua
local HeightShadow = require("shadows.ShadowShapes.HeightShadow")
```
## Functions
<b>HeightShadow</b> heightShadow = HeightShadow:new([[Body]] Body, [Image](https://www.love2d.org/wiki/Image) Texture)<br>
<b>Description:</b> Creates a height map shadow object.
```lua
local newLightWorld = LightWorld:new()
local newBody = Body:new(newLightWorld)
local newTexture = love.graphics.newImage("normalTexture.png")
local newHeightShadow = HeightShadow:new(newBody, newTexture)
```

## Methods
<b>HeightShadow</b>:SetPosition(<i>number</i> x, <i>number</i> y, <i>number</i> z)<br>
<b>Description:</b> Sets the position of the camera on the light world, the 'Z' parameter is for scaling.

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>HeightShadow</b>:GetPosition()<br>
<b>Description:</b> Gets the actual position of the camera on the light world.

[Image](https://www.love2d.org/wiki/Image) Texture = <b>HeightShadow</b>:GetTexture()<br>
<b>Description:</b> Gets the texture of the height map shadow object.

<b>HeightShadow</b>:SetTexture([Image](https://www.love2d.org/wiki/Image) Texture)<br>
<b>Description:</b> Sets the texture of the height map shadow object.

<b>table</b> vertices = <b>HeightShadow</b>:GetVertices()<br>
<b>Description:</b> Gets the vertices of the height map.

<b>HeightShadow</b>:Remove()<br>
<b>Description:</b> Removes the normal map.