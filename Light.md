# The 'Light' Object
![](https://i.imgur.com/PWaQOkK.png)

## Considerations
* Lights and stars use two canvases, one that contains all the shadows and another that contains the final generated light texture.
* The width and height of the light's canvases are two times the radius.
* The size of the star's canvases are the size of the love2d window graphics.
* Canvases use shaders for soft shadow effects.
* Using high radius on normal lights with shaders activated produces bad performance due to the size of the light's canvases.
* Using high radius on stars with shaders activated has a static performance per star, since the radius does not affect the size of the star's canvases.
* Lights can illuminate rooms, stars cannot illuminate rooms.
* Lights have a softness shader that is applied to every particular light, this costs a lot of performance, and can be disabled by setting the Light.Blur attribute to false.

## Importing
```lua
local Light = require("shadows.Light")
local Star = require("shadows.Star")
```

## Functions
Light = <b>Light</b>:new([LightWorld](https://github.com/matiasah/shadows/wiki/LightWorld) World, <i>number</i> Radius)<br>
Light = <b>Star</b>:new([LightWorld](https://github.com/matiasah/shadows/wiki/LightWorld) World, <i>number</i> Radius)<br>
```lua
local newLightWorld = LightWorld:new()
local newLight = Light:new(newLightWorld, 300)
local newStart = Star:new(newLightWorld, 5000)
```

## Methods
<b>Light</b>:SetAngle(<i>number</i> Angle)<br>
<b>Description:</b> Changes the angle of the light.

<i>number</i> Angle = <b>Light</b>:GetAngle()<br>
<b>Description:</b> Gets the angle of the light.

<b>Light</b>:SetPosition(<i>number</i> x, <i>number</i> y[, <i>number</i> z])<br>
<b>Description:</b> Sets the position of the light, z is a optional height value.

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>Light</b>:GetPosition()<br>
<b>Description:</b> Gets the position of the light.

<b>Light</b>:SetColor(<i>number</i> R, <i>number</i> G, <i>number</i> B)<br>
<b>Description:</b> Changes the color of the light.

<i>number</i> R, <i>number</i> G, <i>number</i> B = <b>Light</b>:GetColor()<br>
<b>Description:</b> Gets the color of the light.

<b>Light</b>:SetImage([Image](https://love2d.org/wiki/Image) Image)<br>
<b>Description:</b> Uses a custom image as light.

[Image](https://love2d.org/wiki/Image) Image = <b>Light</b>:GetImage()<br>
<b>Description:</b> Gets the custom image of the light.

<b>Light</b>:SetRadius(<i>number</i> Radius)<br>
<b>Description:</b> Changes the radius of the light.

<b>Light</b>:Remove()<br>
<b>Description:</b> Removes the light.

[Transform](https://github.com/matiasah/shadows/wiki/Transform) transform = <b>Light</b>:GetTransform()<br>
<b>Description:</b> Gets the transform associated with the light.