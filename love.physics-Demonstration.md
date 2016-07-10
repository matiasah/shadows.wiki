```lua
local Shadows = require("shadows")

local LightWorld = Shadows.CreateWorld(1000, 1000)
local Light = Shadows.CreateLight(LightWorld, 300):SetColor(255, 255, 255, 255)

Light:SetPosition(400, 400)

PhysWorld = love.physics.newWorld()
Body = love.physics.newBody(PhysWorld, 300, 300)
BodyPoly = love.physics.newPolygonShape(-10, -10, 10, -10, 10, 10, -10, 10)
BodyCircle = love.physics.newCircleShape(-30, -30, 16)

love.physics.newFixture(Body, BodyPoly)
love.physics.newFixture(Body, BodyCircle)

Body:setAngle(math.rad(-15))

Body2 = love.physics.newBody(PhysWorld, 350, 350)
BodyPoly2 = love.physics.newPolygonShape(-20, -20, 20, -20, 20, 20, -20, 20)
love.physics.newFixture(Body2, BodyPoly2)

LightWorld:SetPhysics(PhysWorld)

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