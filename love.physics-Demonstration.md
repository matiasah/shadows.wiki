```lua
local Shadows = require("shadows")

-- Create a light world
local LightWorld = Shadows.CreateWorld(1000, 1000)

-- Create a light
local Light = Shadows.CreateLight(LightWorld, 300)

Light:SetColor(255, 255, 255, 255)
Light:SetPosition(400, 400)

-- Create a physics world
PhysWorld = love.physics.newWorld()

-- Create a physics body
Body = love.physics.newBody(PhysWorld, 300, 300)
BodyPoly = love.physics.newPolygonShape(-10, -10, 10, -10, 10, 10, -10, 10)
BodyCircle = love.physics.newCircleShape(-30, -30, 16)

love.physics.newFixture(Body, BodyPoly)
love.physics.newFixture(Body, BodyCircle)

Body:setAngle(math.rad(-15))

-- Create another physics body
Body2 = love.physics.newBody(PhysWorld, 350, 350)
BodyPoly2 = love.physics.newPolygonShape(-20, -20, 20, -20, 20, 20, -20, 20)
love.physics.newFixture(Body2, BodyPoly2)

-- Tell the light world to synchronize it's bodies with a physics world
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