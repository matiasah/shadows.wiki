# The 'World' object
## Functions
<b>World</b> World = Shadows.CreateWorld(<i>number</i> Width, <i>number</i> Height)<br>
<b>Description:</b> Creates a light world.

## Methods
<b>World</b>:draw(<i>number</i> x, <i>number</i> y)<br>
<b>Description:</b> Draws the light world<br>

<b>World</b>:update()<br>
<b>Description:</b> Updates the world.

<b>World</b>:SetPhysics(<i>PhysicsWorld</i> World)<br>
<b>Description:</b> Associates a light world with a physics world, so that the objects are updated directly from it. It uses a lot of CPU so it's suggested to avoid using this functionality.

<i>PhysicsWorld</i> World = <b>World</b>:GetPhysics()<br>
<b>Description:</b> Gets the physics world associated to the light world.

<b>World</b>:SetColor(<i>number</i> R, <i>number</i> G, <i>number</i> B)<br>
<b>Description:</b> Changes the ambient color of the world.

<i>number</i> R, <i>number</i> G, <i>number</i> B = <b>World</b>:GetColor()<br>
<b>Description:</b> Gets the ambient color of the world.