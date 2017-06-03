## Importing
```lua
local CircleRoom = require("shadows.Room.CircleRoom")
local RectangleRoom = require("shadows.Room.RectangleRoom")
local PolygonRoom = require("shadows.Room.PolygonRoom")
```
## Functions
<b>CircleRoom</b> Room = CircleRoom:new([LightWorld](https://github.com/matiasah/shadows/wiki/LightWorld) World, <i>number</i> x, <i>number</i> y, <i>number</i> Radius)<br>
<b>Description:</b> Creates a circular room.

<b>PolygonRoom</b> Room = PolygonRoom:new([LightWorld](https://github.com/matiasah/shadows/wiki/LightWorld) World, <i>number</i> x, <i>number</i> x, <i>number</i> Vertices)<br>
<b>Description:</b> Creates a polygon room. The '...' arguments are the vertices of the polygon, local to it's coordinates.

<b>RectangleRoom</b> Room = RectangleRoom:new([LightWorld](https://github.com/matiasah/shadows/wiki/LightWorld) World, <i>number</i> x, <i>number</i> y, <i>number</i> Width, <i>number</i> Height)<br>
<b>Description:</b> Creates a rectangular room.

## Methods
### For 'Room'
<b>Room</b>:Update()<br>
<b>Description:</b> Updates the room. (This method is automatically called internally)

<i>number</i> x, <i>number</i> y = <b>Room</b>:GetPosition()<br>
<b>Description:</b> Gets the position of the room.

<b>Room</b>:SetPosition(<i>number</i> x, <i>number</i> y)<br>
<b>Description:</b> Changes the position of the room.

<i>number</i> x, <i>number</i> y = <b>Room</b>:GetLocalPosition()<br>
<b>Description:</b> Gets the local position of the room.

<b>Room</b>:SetLocalPosition(<i>number</i> x, <i>number</i> y)<br>
<b>Description:</b> Sets the local position of the room.

<i>number</i> rotation = <b>Room</b>:GetRotation()<br>
<b>Description:</b> Gets the rotation of the room.

<b>Room</b>:SetRotation(<i>number</i> rotation)<br>
<b>Description:</b> Changes the rotation of the room.

<i>number</i> rotation = <b>Room</b>:GetLocalRotation()<br>
<b>Description:</b> Gets the local rotation of the room.

<b>Room</b>:SetLocalRotation(<i>number</i> rotation)<br>
<b>Description:</b> Sets the local rotation of the room.

<b>Room</b>:SetColor(<i>number</i> R, <i>number</i> G, <i>number</i> B, <i>number</i> A)<br>
<b>Description:</b> Changes the colors of the room.

<i>number</i> R, <i>number</i> G, <i>number</i> B, <i>number</i> A = <b>Room</b>:GetColor()<br>
<b>Description:</b> Gets the colors of the room.

<b>Room</b>:Remove()<br>
<b>Description:</b> Removes the room.

### For 'CircleRoom'
<b>CircleRoom</b>:SetRadius(<i>number</i> Radius)<br>
<b>Description:</b> Changes the radius of the room.

<i>number</i> Radius = <b>CircleRoom</b>:GetRadius()<br>
<b>Description:</b> Gets the radius of the room.

### For 'PolygonRoom'
<i>table</i> Vertices = <b>PolygonRoom</b>:GetWorldVertices()<br>
<b>Description:</b> Gets the world vertices of the room.

<i>table</i> Vertices = <b>PolygonRoom</b>:GetVertices()<br>
<b>Description:</b> Gets the vertices of the room.

<b>PolygonRoom</b>:SetVertices(...)<br>
<b>Description:</b> Changes the vertices of the room.

### For 'RectangleRoom'
<b>RectangleRoom</b>:SetDimensions(<i>number</i> Width, <i>number</i> Height)<br>
<b>Description:</b> Changes the size of the room.

<i>number</i> Width, <i>number</i> Height = <b>RectangleRoom</b>:GetDimensions()<br>
<b>Description:</b> Gets the size of the room.

<i>number</i> Width = <b>RectangleRoom</b>:GetWidth()<br>
<b>Description:</b> Gets the width of the room.

<i>number</i> Height = <b>RectangleRoom</b>:GetHeight()<br>
<b>Description:</b> Gets the height of the room.