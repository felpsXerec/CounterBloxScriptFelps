local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "Counter Blox | Xeno",
   LoadingTitle = "Counter Blox Script",
   LoadingSubtitle = "by Xeno User",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = nil,
      FileName = "CounterBloxConfig"
   },
   Discord = {
      Enabled = false,
      Invite = "",
      RememberJoins = true
   },
   KeySystem = false,
   KeySettings = {
      Title = "Counter Blox",
      Subtitle = "Key System",
      Note = "No Key Required",
      FileName = "Key",
      SaveKey = false,
      GrabKeyFromSite = false,
      Key = {""}
   }
})

-- Variáveis
local player = game.Players.LocalPlayer
local camera = workspace.CurrentCamera
local runService = game:GetService("RunService")
local userInputService = game:GetService("UserInputService")

-- Estados
local espEnabled = false
local aimbotEnabled = false
local noRecoilEnabled = false
local infiniteAmmoEnabled = false
local fovCircle = nil

-- Configurações
local espSettings = {
    boxes = true,
    names = true,
    distance = true,
    health = true,
    teamCheck = true
}

local aimbotSettings = {
    fov = 100,
    smoothness = 0.5,
    targetPart = "Head",
    teamCheck = true,
    visibleCheck = true
}

-- Funções de Utilidade
local function getCharacter(plr)
    return plr and plr.Character
end

local function getHumanoid(char)
    return char and char:FindFirstChildOfClass("Humanoid")
end

local function isAlive(plr)
    local char = getCharacter(plr)
    local humanoid = getHumanoid(char)
    return humanoid and humanoid.Health > 0
end

local function isTeamMate(plr)
    if not espSettings.teamCheck and not aimbotSettings.teamCheck then return false end
    return plr.Team == player.Team
end

local function getClosestPlayer()
    local closestPlayer = nil
    local shortestDistance = aimbotSettings.fov
    
    for _, plr in pairs(game.Players:GetPlayers()) do
        if plr ~= player and isAlive(plr) then
            if aimbotSettings.teamCheck and isTeamMate(plr) then continue end
            
            local char = getCharacter(plr)
            local targetPart = char and char:FindFirstChild(aimbotSettings.targetPart)
            
            if targetPart then
                local screenPos, onScreen = camera:WorldToViewportPoint(targetPart.Position)
                
                if onScreen or not aimbotSettings.visibleCheck then
                    local mousePos = userInputService:GetMouseLocation()
                    local distance = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
                    
                    if distance < shortestDistance then
                        closestPlayer = plr
                        shortestDistance = distance
                    end
                end
            end
        end
    end
    
    return closestPlayer
end

-- ESP
local espObjects = {}

local function createESP(plr)
    local esp = {
        box = Drawing.new("Square"),
        name = Drawing.new("Text"),
        distance = Drawing.new("Text"),
        healthBar = Drawing.new("Square"),
        healthBarOutline = Drawing.new("Square")
    }
    
    esp.box.Thickness = 2
    esp.box.Filled = false
    esp.box.Color = Color3.fromRGB(255, 255, 255)
    esp.box.Visible = false
    esp.box.ZIndex = 2
    
    esp.healthBar.Filled = true
    esp.healthBar.Thickness = 1
    esp.healthBar.Visible = false
    esp.healthBar.ZIndex = 3
    
    esp.healthBarOutline.Filled = false
    esp.healthBarOutline.Thickness = 1
    esp.healthBarOutline.Color = Color3.fromRGB(0, 0, 0)
    esp.healthBarOutline.Visible = false
    esp.healthBarOutline.ZIndex = 2
    
    esp.name.Center = true
    esp.name.Outline = true
    esp.name.Color = Color3.fromRGB(255, 255, 255)
    esp.name.Visible = false
    esp.name.ZIndex = 2
    esp.name.Size = 13
    
    esp.distance.Center = true
    esp.distance.Outline = true
    esp.distance.Color = Color3.fromRGB(255, 255, 255)
    esp.distance.Visible = false
    esp.distance.ZIndex = 2
    esp.distance.Size = 13
    
    espObjects[plr] = esp
end

local function updateESP()
    for plr, esp in pairs(espObjects) do
        if plr ~= player and isAlive(plr) and espEnabled then
            if espSettings.teamCheck and isTeamMate(plr) then
                esp.box.Visible = false
                esp.name.Visible = false
                esp.distance.Visible = false
                esp.healthBar.Visible = false
                esp.healthBarOutline.Visible = false
                continue
            end
            
            local char = getCharacter(plr)
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            local head = char and char:FindFirstChild("Head")
            local humanoid = getHumanoid(char)
            
            if hrp and head and humanoid then
                local screenPos, onScreen = camera:WorldToViewportPoint(hrp.Position)
                
                if onScreen then
                    local headPos = camera:WorldToViewportPoint(head.Position + Vector3.new(0, 0.5, 0))
                    local legPos = camera:WorldToViewportPoint(hrp.Position - Vector3.new(0, 3, 0))
                    
                    local height = math.abs(headPos.Y - legPos.Y)
                    local width = height / 2
                    
                    if espSettings.boxes then
                        esp.box.Size = Vector2.new(width, height)
                        esp.box.Position = Vector2.new(screenPos.X - width/2, screenPos.Y - height/2)
                        esp.box.Visible = true
                    else
                        esp.box.Visible = false
                    end
                    
                    if espSettings.health then
                        local healthPercent = humanoid.Health / humanoid.MaxHealth
                        esp.healthBar.Size = Vector2.new(2, height * healthPercent)
                        esp.healthBar.Position = Vector2.new(screenPos.X - width/2 - 5, screenPos.Y - height/2 + (height * (1 - healthPercent)))
                        esp.healthBar.Color = Color3.fromRGB(255 * (1 - healthPercent), 255 * healthPercent, 0)
                        esp.healthBar.Visible = true
                        
                        esp.healthBarOutline.Size = Vector2.new(2, height)
                        esp.healthBarOutline.Position = Vector2.new(screenPos.X - width/2 - 5, screenPos.Y - height/2)
                        esp.healthBarOutline.Visible = true
                    else
                        esp.healthBar.Visible = false
                        esp.healthBarOutline.Visible = false
                    end
                    
                    if espSettings.names then
                        esp.name.Text = plr.Name
                        esp.name.Position = Vector2.new(screenPos.X, screenPos.Y - height/2 - 15)
                        esp.name.Visible = true
                    else
                        esp.name.Visible = false
                    end
                    
                    if espSettings.distance then
                        local distance = math.floor((hrp.Position - camera.CFrame.Position).Magnitude)
                        esp.distance.Text = tostring(distance) .. "m"
                        esp.distance.Position = Vector2.new(screenPos.X, screenPos.Y + height/2 + 5)
                        esp.distance.Visible = true
                    else
                        esp.distance.Visible = false
                    end
                else
                    esp.box.Visible = false
                    esp.name.Visible = false
                    esp.distance.Visible = false
                    esp.healthBar.Visible = false
                    esp.healthBarOutline.Visible = false
                end
            end
        else
            esp.box.Visible = false
            esp.name.Visible = false
            esp.distance.Visible = false
            esp.healthBar.Visible = false
            esp.healthBarOutline.Visible = false
        end
    end
end

-- Criar FOV Circle
local function createFOVCircle()
    fovCircle = Drawing.new("Circle")
    fovCircle.Thickness = 2
    fovCircle.NumSides = 32
    fovCircle.Radius = aimbotSettings.fov
    fovCircle.Filled = false
    fovCircle.Color = Color3.fromRGB(255, 255, 255)
    fovCircle.Transparency = 1
    fovCircle.Visible = false
end

createFOVCircle()

-- Tab Combat
local CombatTab = Window:CreateTab("⚔️ Combat", 4483362458)

local AimbotSection = CombatTab:CreateSection("Aimbot")

local AimbotToggle = CombatTab:CreateToggle({
   Name = "Aimbot",
   CurrentValue = false,
   Flag = "AimbotToggle",
   Callback = function(Value)
      aimbotEnabled = Value
   end,
})

local FOVSlider = CombatTab:CreateSlider({
   Name = "FOV",
   Range = {50, 500},
   Increment = 10,
   Suffix = "px",
   CurrentValue = 100,
   Flag = "FOVSlider",
   Callback = function(Value)
      aimbotSettings.fov = Value
      fovCircle.Radius = Value
   end,
})

local SmoothnessSlider = CombatTab:CreateSlider({
   Name = "Smoothness",
   Range = {0, 1},
   Increment = 0.05,
   CurrentValue = 0.5,
   Flag = "SmoothnessSlider",
   Callback = function(Value)
      aimbotSettings.smoothness = Value
   end,
})

local TargetPartDropdown = CombatTab:CreateDropdown({
   Name = "Target Part",
   Options = {"Head", "Torso", "HumanoidRootPart"},
   CurrentOption = {"Head"},
   MultipleOptions = false,
   Flag = "TargetPartDropdown",
   Callback = function(Option)
      aimbotSettings.targetPart = Option[1]
   end,
})

local TeamCheckToggle = CombatTab:CreateToggle({
   Name = "Team Check",
   CurrentValue = true,
   Flag = "TeamCheckToggle",
   Callback = function(Value)
      aimbotSettings.teamCheck = Value
   end,
})

local ShowFOVToggle = CombatTab:CreateToggle({
   Name = "Show FOV Circle",
   CurrentValue = false,
   Flag = "ShowFOVToggle",
   Callback = function(Value)
      fovCircle.Visible = Value
   end,
})

local WeaponSection = CombatTab:CreateSection("Weapon")

local NoRecoilToggle = CombatTab:CreateToggle({
   Name = "No Recoil",
   CurrentValue = false,
   Flag = "NoRecoilToggle",
   Callback = function(Value)
      noRecoilEnabled = Value
   end,
})

local InfiniteAmmoToggle = CombatTab:CreateToggle({
   Name = "Infinite Ammo",
   CurrentValue = false,
   Flag = "InfiniteAmmoToggle",
   Callback = function(Value)
      infiniteAmmoEnabled = Value
   end,
})

-- Tab Visuals
local VisualsTab = Window:CreateTab("👁️ Visuals", 4483362458)

local ESPSection = VisualsTab:CreateSection("ESP")

local ESPToggle = VisualsTab:CreateToggle({
   Name = "ESP Enabled",
   CurrentValue = false,
   Flag = "ESPToggle",
   Callback = function(Value)
      espEnabled = Value
      if not Value then
         for _, esp in pairs(espObjects) do
            esp.box.Visible = false
            esp.name.Visible = false
            esp.distance.Visible = false
            esp.healthBar.Visible = false
            esp.healthBarOutline.Visible = false
         end
      end
   end,
})

local BoxesToggle = VisualsTab:CreateToggle({
   Name = "Boxes",
   CurrentValue = true,
   Flag = "BoxesToggle",
   Callback = function(Value)
      espSettings.boxes = Value
   end,
})

local NamesToggle = VisualsTab:CreateToggle({
   Name = "Names",
   CurrentValue = true,
   Flag = "NamesToggle",
   Callback = function(Value)
      espSettings.names = Value
   end,
})

local DistanceToggle = VisualsTab:CreateToggle({
   Name = "Distance",
   CurrentValue = true,
   Flag = "DistanceToggle",
   Callback = function(Value)
      espSettings.distance = Value
   end,
})

local HealthToggle = VisualsTab:CreateToggle({
   Name = "Health Bar",
   CurrentValue = true,
   Flag = "HealthToggle",
   Callback = function(Value)
      espSettings.health = Value
   end,
})

local ESPTeamCheckToggle = VisualsTab:CreateToggle({
   Name = "Team Check",
   CurrentValue = true,
   Flag = "ESPTeamCheckToggle",
   Callback = function(Value)
      espSettings.teamCheck = Value
   end,
})

-- Inicializar ESP para jogadores existentes
for _, plr in pairs(game.Players:GetPlayers()) do
    if plr ~= player then
        createESP(plr)
    end
end

-- Criar ESP para novos jogadores
game.Players.PlayerAdded:Connect(function(plr)
    createESP(plr)
end)

-- Limpar ESP quando jogador sai
game.Players.PlayerRemoving:Connect(function(plr)
    if espObjects[plr] then
        for _, drawing in pairs(espObjects[plr]) do
            drawing:Remove()
        end
        espObjects[plr] = nil
    end
end)

-- Loop principal
runService.RenderStepped:Connect(function()
    -- Atualizar FOV Circle
    local mousePos = userInputService:GetMouseLocation()
    fovCircle.Position = mousePos
    
    -- Aimbot
    if aimbotEnabled and userInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
        local target = getClosestPlayer()
        if target then
            local char = getCharacter(target)
            local targetPart = char and char:FindFirstChild(aimbotSettings.targetPart)
            if targetPart then
                local targetPos = camera:WorldToViewportPoint(targetPart.Position)
                local currentPos = mousePos
                
                local newPos = currentPos:Lerp(Vector2.new(targetPos.X, targetPos.Y), aimbotSettings.smoothness)
                mousemoverel(newPos.X - currentPos.X, newPos.Y - currentPos.Y)
            end
        end
    end
    
    -- Atualizar ESP
    updateESP()
end)

Rayfield:LoadConfiguration()
