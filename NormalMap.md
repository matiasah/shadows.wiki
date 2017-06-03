# NormalMap
## Importing
```lua
local NormalMap = require("shadows.NormalMap")
```
## Functions
<b>NormalMap</b> World = NormalMap:new([LightWorld](https://github.com/matiasah/shadows/wiki/LightWorld) LightWorld, [Image](https://www.love2d.org/wiki/Image))<br>
<b>Description:</b> Creates a light world.
```lua
local newNormalMap = NormalMap:new()
```

## Methods
<b>NormalMap</b>:SetPosition(<i>number</i> x, <i>number</i> y, <i>number</i> z)<br>
<b>Description:</b> Sets the position of the camera on the light world, the 'Z' parameter is for scaling.

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>NormalMap</b>:GetPosition()<br>
<b>Description:</b> Gets the actual position of the camera on the light world.

<b>NormalMap</b>:Remove()<br>
<b>Description:</b> Removes the normal map.