# The 'Shape' Object
## Functions
<b>CircleShape</b> = Shadows.CreateCircle(<b>Body</b> Body, <i>number</i> x, <i>number</i> y, <i>number</i> Radius)<br>
<b>Description:</b> Creates a circle shape.

<b>PolygonShape</b> = Shadows.CreatePolygon(<b>Body</b> Body, <i>number</i> x, <i>number</i> y, <i>table</i> Vertices)<br>
<b>Description:</b> Creates a polygon shape.

## Methods
### For 'Shape'
<b>Shape</b>:Remove()<br>
<b>Description:</b> Removes a shape.

### For 'CircleShape'
<b>CircleShape</b>:SetRadius(<i>number</i> Radius)<br>
<b>Description:</b> Changes the radius of a circle shape.

<i>number</i> Radius = <b>CircleShape</b>:GetRadius()<br>
<b>Description:</b> Gets the radius of a circle shape.

<b>CircleShape</b>:SetPosition(<i>number</i> x, <i>number</i> y)<br>
<b>Description:</b> Changes the position of the circle shape.

<i>number</i> x, <i>number</i> y = <b>CircleShape</b>:GetPosition()<br>
<b>Description:</b> Gets the position of the circle shape.

### For 'PolygonShape'
<b>PolygonShape</b>:SetVertices(...)<br>
<b>Description:</b> Changes the vertices of the polygon shape.

<i>table</i> Vertices = <b>PolygonShape</b>:GetVertices()<br>
<b>Description:</b> Gets the vertices of the polygon shape.