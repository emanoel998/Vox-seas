-- VoxSeas AutoFarm + ESP (Rayfield GUI) -- Instructions: -- 1) Paste this script into your executor and run while in-game. -- 2) If you use a different GUI library, replace the Rayfield loader line accordingly. -- 3) Use the toggles in the GUI to enable/disable AutoFarm, AutoAttack, ESP, and performance options. -- 4) This script uses Roblox Highlight for outline-only ESP. Works with most games but may --    require small name/path tweaks depending on the game's object names.

-- ======= CONFIG ======= local RAYFIELD_URL = "https://raw.githubusercontent.com/shlexware/Rayfield/main/source" local AUTO_FARM_SEARCH_NAMES = {"Fruit", "Tree", "Bush", "Resource", "Chest"} -- common names; add the resource names used by VoxSeas local AUTO_FARM_RADIUS = 200 local AUTO_ATTACK_RADIUS = 80 local TARGET_PRIORITY = {"Boss", "NPC", "Enemy", "Mob"} -- order to prefer targets by name local TELEPORT_TO_RESOURCE = true -- use character HumanoidRootPart CFrame to go to resource (may be detected in some games)

-- ======= SERVICES ======= local Players = game:GetService("Players") local RunService = game:GetService("RunService") local Workspace = game:GetService("Workspace") local TweenService = game:GetService("TweenService") local LocalPlayer = Players.LocalPlayer local Character = LocalPlayer and LocalPlayer.Character or nil local RootPart = nil if Character then RootPart = Character:FindFirstChild("HumanoidRootPart") end

-- ======= UTIL ======= local function safeGetCharacter() local char = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait() return char end

local function distance2(a, b) return (a.Position - b.Position).Magnitude end

local function findClosestResource() local root = safeGetCharacter():WaitForChild("HumanoidRootPart") local best local bestDist = math.huge for _, candidate in pairs(Workspace:GetDescendants()) do if candidate:IsA("BasePart") or candidate:IsA("Model") then local name = candidate.Name for _, key in ipairs(AUTO_FARM_SEARCH_NAMES) do if string.find(name:lower(), key:lower()) then local pos if candidate:IsA("Model") then pos = candidate:FindFirstChildWhichIsA("BasePart") or candidate:FindFirstChild("HumanoidRootPart") else pos = candidate end if pos then local mag = (root.Position - pos.Position).Magnitude if mag < AUTO_FARM_RADIUS and mag < bestDist then bestDist = mag best = candidate end end end end end end return best end

local function findClosestEnemy() local root = safeGetCharacter():WaitForChild("HumanoidRootPart") local best local bestDist = math.huge for _, npc in ipairs(Workspace:GetDescendants()) do if npc:IsA("Model") then local humanoid = npc:FindFirstChildOfClass("Humanoid") local hrp = npc:FindFirstChild("HumanoidRootPart") if humanoid and hrp and npc ~= Character then local name = npc.Name local score = 999 for idx, p in ipairs(TARGET_PRIORITY) do if string.find(name:lower(), p:lower()) then score = idx break end end local mag = (root.Position - hrp.Position).Magnitude if mag < AUTO_ATTACK_RADIUS and mag < bestDist then bestDist = mag best = npc end end end end return best end

-- ======= ESP ======= local ESP_Storage = {} local function createHighlightFor(targetModel) if not targetModel or not targetModel:IsA("Instance") then return end -- Avoid duplicates if ESP_Storage[targetModel] and ESP_Storage[targetModel].Instance and ESP_Storage[targetModel].Instance.Parent then return ESP_Storage[targetModel].Instance end local ok, Highlight = pcall(function() local h = Instance.new("Highlight") -- Outline-only style: set FillTransparency = 1 and use OutlineColor h.FillTransparency = 1 h.OutlineTransparency = 0 h.OutlineColor = Color3.fromRGB(255, 255, 0) h.Parent = targetModel h.Adornee = targetModel:IsA("Model") and targetModel:FindFirstChildWhichIsA("BasePart") or targetModel h.AlwaysOnTop = true return h end) if ok then ESP_Storage[targetModel] = {Instance = Highlight} return Highlight else return nil end end

local function removeHighlight(targetModel) local rec = ESP_Storage[targetModel] if rec and rec.Instance then pcall(function() rec.Instance:Destroy() end) end ESP_Storage[targetModel] = nil end

local function clearAllESP() for k, v in pairs(ESP_Storage) do if v.Instance then pcall(function() v.Instance:Destroy() end) end end ESP_Storage = {} end

-- ======= ACTION HELPERS ======= local function teleportToPosition(cframe) if not safeGetCharacter() then return end local char = safeGetCharacter() local hrp = char:FindFirstChild("HumanoidRootPart") if not hrp then return end -- Smooth teleport with tween to reduce anti-cheat flags (still may be detected) local tweenInfo = TweenInfo.new(0.25, Enum.EasingStyle.Linear) pcall(function() TweenService:Create(hrp, tweenInfo, {CFrame = cframe}):Play() end) end

local function interactWithResource(resource) if not resource then return end -- Try :FireServer() on ClickDetectors or ProximityPrompts if available local cd = resource:FindFirstChildOfClass("ClickDetector") if cd and cd.Parent then pcall(function() cd:FireClick(LocalPlayer) end) return end local prompt = resource:FindFirstChildOfClass("ProximityPrompt") if prompt then pcall(function() prompt:InputHoldBegin() prompt:InputHoldEnd() end) return end -- If resource is a model, try touching it by teleporting near it local part = resource:IsA("BasePart") and resource or resource:FindFirstChildWhichIsA("BasePart") if part and TELEPORT_TO_RESOURCE then pcall(function() teleportToPosition(part.CFrame + Vector3.new(0, 3, 0)) end) end end

local function attackTarget(npc) if not npc then return end -- Many games have a remote for dealing damage. This is a generic approach: -- try to fire nearby 'Hit' remotes in common locations. If you know the game's remotes, -- replace this with the exact remote invocation. local remotes = {} -- search for remote events under ReplicatedStorage or Workspace pcall(function() for _, r in pairs(game:GetService("ReplicatedStorage"):GetDescendants()) do if r:IsA("RemoteEvent") or r:IsA("RemoteFunction") then table.insert(remotes, r) end end end) -- naive approach: try to call remotes with the target's HumanoidRootPart local hrp = npc:FindFirstChild("HumanoidRootPart") for _, r in ipairs(remotes) do pcall(function() if r:IsA("RemoteEvent") then r:FireServer(hrp or npc) elseif r:IsA("RemoteFunction") then r:InvokeServer(hrp or npc) end end) end end

-- ======= GUI (Rayfield) ======= local Rayfield = loadstring(game:HttpGet(RAYFIELD_URL))() local Window = Rayfield:CreateWindow({ Name = "VoxSeas — AutoFarm & ESP", LoadingTitle = "VoxSeas Helper", LoadingSubtitle = "by ChatGPT", ConfigurationSaving = { Enabled = true, FolderName = "VoxSeasHelper", -- create a folder in your executor's saved configs FileName = "config" } })

local FarmTab = Window:CreateTab("Farm") local EspTab = Window:CreateTab("ESP") local MiscTab = Window:CreateTab("Misc")

-- Farm Controls local AutoFarmToggle = FarmTab:CreateToggle({ Name = "Auto Farm", CurrentValue = false, Flag = "AutoFarm", Callback = function(value) end })

local AutoAttackToggle = FarmTab:CreateToggle({ Name = "Auto Attack NPCs", CurrentValue = false, Flag = "AutoAttack", Callback = function(value) end })

local FarmIntervalSlider = FarmTab:CreateSlider({ Name = "Farm Interval (s)", Range = {0.1, 3}, Increment = 0.1, Suffix = "seconds", CurrentValue = 0.6, Flag = "FarmInterval" })

local AttackIntervalSlider = FarmTab:CreateSlider({ Name = "Attack Interval (s)", Range = {0.1, 2}, Increment = 0.05, Suffix = "seconds", CurrentValue = 0.3, Flag = "AttackInterval" })

-- ESP Controls local EspToggle = EspTab:CreateToggle({ Name = "Enable ESP", CurrentValue = false, Flag = "EnableESP", Callback = function(value) if not value then clearAllESP() end end })

local EspOutlineColorPicker = EspTab:CreateColorPicker({ Name = "ESP Outline Color", Default = Color3.fromRGB(255, 255, 0), Callback = function(color) for _, v in pairs(ESP_Storage) do if v.Instance and v.Instance.OutlineColor then v.Instance.OutlineColor = color end end end })

EspTab:CreateParagraph({Title = "Notes:", Content = "ESP uses Highlight. If the game heavily obfuscates models or uses Nonstandard instances, ESP might need manual tuning."})

-- Misc MiscTab:CreateButton({Name = "Unload Script (cleanup)", Callback = function() AutoFarmToggle:Set(false) AutoAttackToggle:Set(false) EspToggle:Set(false) clearAllESP() Rayfield:Unload() end})

MiscTab:CreateLabel("Performance & Safety") local AntiLagToggle = MiscTab:CreateToggle({Name = "Anti-Lag (remove particles)", CurrentValue = false, Flag = "AntiLag"}) local HideUI = MiscTab:CreateToggle({Name = "Hide Rayfield Title Bar", CurrentValue = false, Flag = "HideTitle"})

-- ======= CORE LOOPS ======= local lastFarmTick = 0 local lastAttackTick = 0

RunService.Heartbeat:Connect(function(dt) -- refresh character refs Character = LocalPlayer and LocalPlayer.Character or safeGetCharacter() RootPart = Character and Character:FindFirstChild("HumanoidRootPart") or nil

-- Anti-lag: remove particle effects if enabled
if Rayfield.Flags and Rayfield.Flags.AntiLag and Rayfield.Flags.AntiLag.Value then
    for _, v in pairs(Workspace:GetDescendants()) do
        if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Sparkles") then
            pcall(function() v.Enabled = false end)
        end
    end
end

-- AutoFarm
if Rayfield.Flags and Rayfield.Flags.AutoFarm and Rayfield.Flags.AutoFarm.Value then
    local now = tick()
    if now - lastFarmTick >= (Rayfield.Flags.FarmInterval and Rayfield.Flags.FarmInterval.Value or 0.6) then
        lastFarmTick = now
        local resource = findClosestResource()
        if resource then
            -- create ESP on resource if ESP enabled
            if Rayfield.Flags.EnableESP and Rayfield.Flags.EnableESP.Value then
                createHighlightFor(resource)
            end
            -- interact
            pcall(function() interactWithResource(resource) end)
        end
    end
end

-- AutoAttack
if Rayfield.Flags and Rayfield.Flags.AutoAttack and Rayfield.Flags.AutoAttack.Value then
    local now = tick()
    if now - lastAttackTick >= (Rayfield.Flags.AttackInterval and Rayfield.Flags.AttackInterval.Value or 0.3) then
        lastAttackTick = now
        local enemy = findClosestEnemy()
        if enemy then
            if Rayfield.Flags.EnableESP and Rayfield.Flags.EnableESP.Value then
                createHighlightFor(enemy)
            end
            pcall(function() attackTarget(enemy) end)
        end
    end
end

-- ESP scanning: keep highlights in sync
if Rayfield.Flags and Rayfield.Flags.EnableESP and Rayfield.Flags.EnableESP.Value then
    -- add highlights for relevant models (players and resources)
    -- players
    for _, pl in pairs(Players:GetPlayers()) do
        if pl ~= LocalPlayer and pl.Character and pl.Character:FindFirstChild("HumanoidRootPart") then
            createHighlightFor(pl.Character)
        end
    end
    -- resources
    for _, candidate in pairs(Workspace:GetDescendants()) do
        if candidate:IsA("Model") or candidate:IsA("BasePart") then
            for _, key in ipairs(AUTO_FARM_SEARCH_NAMES) do
                if string.find(candidate.Name:lower(), key:lower()) then
                    createHighlightFor(candidate)
                    break
                end
            end
        end
    end
end

end)

-- Clean up on teleport/exit LocalPlayer.OnTeleport:Connect(function(State) if State == Enum.TeleportState.Started then clearAllESP() end end)

-- Final note for user print("VoxSeas Helper loaded. Use the GUI to toggle features. Configure names in AUTO_FARM_SEARCH_NAMES if some resources are not detected.")

