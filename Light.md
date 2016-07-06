# The 'Light' object
Light = Shadows.CreateLight(<i>World</i> World, <i>number</i> Radius)<br>
Light = Shadows.CreateStar(<i>World</i> World, <i>number</i> Radius)<br>
# Methods
<b>Light</b>:SetAngle(<i>number</i> Angle)<br>
<b>Description:</b> Changes the angle of the light.

<i>number</i> Angle = <b>Light</b>:GetAngle()<br>
<b>Description:</b> Gets the angle of the light.

<b>Light</b>:SetPosition(<i>number</i> x, <i>number</i> y[, <i>number</i> z])<br>
<b>Description:</b> Sets the position of the light, z is a optional height value.

<i>number</i> x, <i>number</i> y, <i>number</i> z = <b>Light</b>:GetPosition()<br>
<b>Description:</b> Gets the position of the light.