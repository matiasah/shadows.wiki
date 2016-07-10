# Introduction
This is my dynamic shadows & lights library for löve, it uses the MIT license so you can use it for almost any project.
![](http://i.imgur.com/BJDKy8m.png)

# Features
* Using canvases to optimize the drawing process
* Using bloor/bloom/aberration shaders

# Quick setup & example
```lua
local Shadows = require("shadows")
local LightWorld = Shadows.CreateWorld(5000, 5000) -- 5000x5000 light world size

function love.draw()
	LightWorld:draw(0, 0)
end

function love.update()
	LightWorld:update()
end
```

# Classes
#### [[World]]
#### [[Body]]
#### [[Light]]
#### [[Room]]
#### [[Shape]]