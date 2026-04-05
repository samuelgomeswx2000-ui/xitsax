-- Script Simples de Voo (Fly)
local player = game.Players.LocalPlayer
local mouse = player:GetMouse()

local flying = false
local speed = 50

function toggleFly()
    flying = not flying
    local character = player.Character
    local human = character:WaitForChild("Humanoid")
    local root = character:WaitForChild("HumanoidRootPart")
    
    if flying then
        local bv = Instance.new("BodyVelocity", root)
        bv.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
        bv.Velocity = Vector3.new(0, 0, 0)
        bv.Name = "FlightVelocity"
        
        task.spawn(function()
            while flying do
                bv.Velocity = workspace.CurrentCamera.CFrame.LookVector * speed
                task.wait()
            end
            bv:Destroy()
        end)
    end
end

-- Pressione 'F' para ativar/desativar
mouse.KeyDown:Connect(function(key)
    if key:lower() == "f" then
        toggleFly()
    end
end)
