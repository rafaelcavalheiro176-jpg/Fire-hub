-- Script completo para Blox Fruits (modular)
local player = game.Players.LocalPlayer
local runService = game:GetService("RunService")

-- CONFIGURAÇÕES
local config = {
    autoFarm = true,
    autoFruit = true,
    autoQuest = true,
    autoRaid = false,
    autoSkills = true,
    teleportEnabled = true,
    targetMob = "Bandit",
    fruitList = {"Magma", "Light", "Dragon"}
}

-- FUNÇÃO: Auto Quest
function getQuest()
    local questNPC = workspace:FindFirstChild("QuestNPC")
    if questNPC then
        player.Character.HumanoidRootPart.CFrame = questNPC.HumanoidRootPart.CFrame
        fireproximityprompt(questNPC.ProximityPrompt)
    end
end

-- FUNÇÃO: Auto Farm
function farmMob()
    for _, mob in pairs(workspace.Enemies:GetChildren()) do
        if mob.Name == config.targetMob and mob:FindFirstChild("Humanoid") and mob.Humanoid.Health > 0 then
            player.Character.HumanoidRootPart.CFrame = mob.HumanoidRootPart.CFrame + Vector3.new(0, 5, 0)
            mob.Humanoid:TakeDamage(50) -- Simula ataque
        end
    end
end

-- FUNÇÃO: Auto Skills
function useSkills()
    local keys = {"Z", "X", "C", "V"}
    for _, key in pairs(keys) do
        game:GetService("VirtualInputManager"):SendKeyEvent(true, key, false, game)
        wait(0.2)
    end
end

-- FUNÇÃO: Auto Fruit
function findFruit()
    for _, obj in pairs(workspace:GetChildren()) do
        if table.find(config.fruitList, obj.Name) then
            player.Character.HumanoidRootPart.CFrame = obj.CFrame
        end
    end
end

-- LOOP PRINCIPAL
runService.RenderStepped:Connect(function()
    if config.autoQuest then getQuest() end
    if config.autoFarm then farmMob() end
    if config.autoSkills then useSkills() end
    if config.autoFruit then findFruit() end
end)
