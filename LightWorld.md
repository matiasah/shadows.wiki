# The 'LightWorld' Object
## Importing
```lua
local LightWorld = require("shadows.LightWorld")
```
## Functions
<b>LightWorld</b> World = LightWorld:new()<br>
<b>Description:</b> Creates a light world.
```lua
local newLightWorld = LightWorld:new()
```

## Methods
<b>LightWorld</b>:Draw()<br>
<b>Description:</b> Draws the light world<br>

<b>LightWorld</b>:Update()<br>
<b>Description:</b> Updates the world.

<b>LightWorld</b>:SetPhysics([PhysicsWorld](http://www.love2d.org/wiki/World) World)<br>
<b>Description:</b> Associates a light world with a physics world, so that the objects are updated directly from it. It uses a lot of CPU so it's suggested to avoid using this functionality.

[PhysicsWorld](http://www.love2d.org/wiki/World) World = <b>LightWorld</b>:GetPhysics()<br>
<b>Description:</b> Gets the physics world associated to the light world.

<b>LightWorld</b>:SetColor(<i>number</i> R, <i>number</i> G, <i>number</i> B)<br>
<b>Description:</b> Changes the ambient color of the world.

<b>LightWorld</b>:SetPosition(<i>number</i> x, <i>number</i> y, <i>number</i> z)<br>
<b>Description:</b> Sets the position of the camera on the light world, the 'Z' parameter is for scaling.

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>LightWorld</b>:GetPosition()<br>
<b>Description:</b> Gets the actual position of the camera on the light world.

<i>number</i> R, <i>number</i> G, <i>number</i> B = <b>LightWorld</b>:GetColor()<br>
<b>Description:</b> Gets the ambient color of the world.

<b>LightWorld</b>:Resize(<i>number</i> Width, <i>number</i> Height)<br>
<b>Description:</b> Resizes the light world to fit a custom window size.

<b>LightWorld</b>:ForceUpdate()<br>
<b>Description:</b> Forces the world to update the shadows.

## Callbacks
<b>LightWorld</b>:DrawShadows([Light](https://github.com/matiasah/shadows/wiki/Light) Light)<br>
<b>Description:</b> Called when the lights require to draw the custom shadow shapes on their canvas (i.e the shadow of a player).

<b>LightWorld</b>:DrawSprites([Light](https://github.com/matiasah/shadows/wiki/Light) Light)<br>
<b>Description:</b> Called when the lights require to draw the custom images to cover shadows (i.e. the body of a player covering his shadow).