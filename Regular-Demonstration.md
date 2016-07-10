```lua
local Shadows = require("shadows")

local LightWorld = Shadows.CreateWorld(1000, 1000)
local Light = Shadows.CreateLight(LightWorld, 300):SetColor(255, 255, 255, 255)

Light:SetPosition(400, 400)

local Body = Shadows.CreateBody(LightWorld)
Shadows.CreatePolygon(Body, -10, -10, 10, -10, 10, 10, -10, 10)
Shadows.CreateCircle(Body, -30, -30, 16)

Body:SetPosition(300, 300)
Body:SetAngle(-15)

local Body2 = Shadows.CreateBody(LightWorld)
Shadows.CreatePolygon(Body2, -20, -20, 20, -20, 20, 20, -20, 20)

Body2:SetPosition(350, 350)

function love.draw()
	love.graphics.setColor(255, 255, 255, 255)
	love.graphics.rectangle("fill", 0, 0, love.graphics.getDimensions())
	LightWorld:draw(0, 0)
end

function love.update()
	local a = love.timer.getTime()
	Light:SetPosition(love.mouse.getX(), love.mouse.getY(), 1.1)
	LightWorld:update()
end

function love.mousepressed()
	Light = Shadows.CreateLight(LightWorld, 300):SetColor(math.random(0, 255), math.random(0, 255), math.random(0, 255), math.random(0, 255))
end
```