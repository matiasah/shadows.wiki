# Simple setup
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