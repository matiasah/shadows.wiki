# ImageShadow
![](http://i.imgur.com/yh5PXOh.png)
## Importing
```lua
local ImageShadow = require("shadows.ShadowShapes.ImageShadow")
```
## Functions
<b>ImageShadow</b> imageShadow = ImageShadow:new([[Body]] Body, [Image](https://www.love2d.org/wiki/Image) Texture[, <i>number</i> Width, <i>number</i> Height])<br>
<b>Description:</b> Creates a image shadow object. The lighter a pixel is, the darker the shadow is.
```lua
local newLightWorld = LightWorld:new()
local newBody = Body:new(newLightWorld)
local newTexture = love.graphics.newImage("texture.png")
local newImageShadow = ImageShadow:new(newBody, newTexture)
```

## Methods
<b>ImageShadow</b>:SetPosition(<i>number</i> x, <i>number</i> y, <i>number</i> z)<br>
<b>Description:</b> Sets the position of the camera on the light world, the 'Z' parameter is for scaling.

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>ImageShadow</b>:GetPosition()<br>
<b>Description:</b> Gets the actual position of the camera on the light world.

[Image](https://www.love2d.org/wiki/Image) Texture = <b>ImageShadow</b>:GetTexture()<br>
<b>Description:</b> Gets the texture of the image shadow object.

<b>ImageShadow</b>:SetTexture([Image](https://www.love2d.org/wiki/Image) Texture)<br>
<b>Description:</b> Sets the texture of the image shadow object.

<b>ImageShadow</b>:Remove()<br>
<b>Description:</b> Removes the image shadow.