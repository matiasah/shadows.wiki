# The 'Shadow' Object
## Importing
```lua
local CircleShadow = require("shadows.ShadowShapes.CircleShadow")
local PolygonShadow = require("shadows.ShadowShapes.PolygonShadow")
```

## Functions
<b>CircleShadow</b> circleShadow = CircleShadow:new(<b>Body</b> Body, <i>number</i> x, <i>number</i> y, <i>number</i> Radius)<br>
<b>Description:</b> Creates a circle shape.

<b>PolygonShadow</b> polygonShadow = PolygonShadow:new(<b>Body</b> Body, ...)<br>
<b>Description:</b> Creates a polygon shape.
```lua
local newWorld = World:new()
local newBody = Body:new(newWorld)
local newCircleShadow = CircleShadow:new(newBody, 0, 0, 64)
local newPolygonhadow = PolygonShadow:new(newBody, 0, 0, 10, 0, 10, 10, 0, 10)
```

## Methods
### For 'Shape'
<b>Shape</b>:Remove()<br>
<b>Description:</b> Removes a shape.

### For 'CircleShadow'
<b>CircleShadow</b>:SetRadius(<i>number</i> Radius)<br>
<b>Description:</b> Changes the radius of a circle shape.

<i>number</i> Radius = <b>CircleShadow</b>:GetRadius()<br>
<b>Description:</b> Gets the radius of a circle shape.

<b>CircleShadow</b>:SetPosition(<i>number</i> x, <i>number</i> y)<br>
<b>Description:</b> Changes the position of the circle shape.

<i>number</i> x, <i>number</i> y = <b>CircleShadow</b>:GetPosition()<br>
<b>Description:</b> Gets the position of the circle shape.

### For 'PolygonShadow'
<b>PolygonShadow</b>:SetVertices(...)<br>
<b>Description:</b> Changes the vertices of the polygon shape.

<i>table</i> Vertices = <b>PolygonShadow</b>:GetVertices()<br>
<b>Description:</b> Gets the vertices of the polygon shape.