# Introduction
This is my dynamic shadows & lights library for löve, it uses the MIT license so you can use it for almost any project.
![](http://i.imgur.com/DDRwRyL.png)
![](http://i.imgur.com/XEgzypQ.png)
![](http://i.imgur.com/oA9Z7ir.png)

# Features
* Using canvases to optimize the drawing process
* Radial blur & some extra shaders
* Top view 3D shadows (the casted shadow is generated according to the altitude of the light and the body)
* Polygon & Circle shapes
* Stars (lights unable to cover rooms)
* Rooms (dark sectors which stars cannot cover)
* Normal maps

# Installation
Just drag the "shadows" folder inside your project folder (notice that the root of this repository is the shadows folder).

# Usage Example
```lua
local Shadows = require("shadows")
local LightWorld = require("shadows.LightWorld")
local newLightWorld = LightWorld:new()

function love.draw()
	newLightWorld:draw(0, 0)
end

function love.update()
	newLightWorld:update()
end
```

# Classes
#### [[LightWorld]]
#### [[Body]]
#### [[Light]]
#### [[Room]]
#### [[Shape]]
#### [[NormalMap]]
#### [[Transform]]
#### [[BodyTransform]]

# Demonstrations
#### [[Love Physics|love.physics Demonstration]]
#### [[Standard|Standard Demonstration]]