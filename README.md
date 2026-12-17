
-- 🔥 SIX SEVEN FARMA AURA
-- Delta Executor | Mobile

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "SIXSEVEN"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 240, 0, 190)
frame.Position = UDim2.new(0.5, -120, 0.5, -95)
frame.BackgroundColor3 = Color3.fromRGB(15,15,15)
frame.Active = true
frame.Draggable = true
frame.Parent = gui

Instance.new("UICorner",frame).CornerRadius = UDim.new(0,14)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,0,0,42)
title.BackgroundColor3 = Color3.fromRGB(180,0,0)
title.Text = "🔥 SIX SEVEN"
title.TextColor3 = Color3.new(1,1,1)
title.Font = Enum.Font.GothamBold
title.TextSize = 20
title.Parent = frame

local function createButton(name,y)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(0.85,0,0,42)
    b.Position = UDim2.new(0.075,0,0,y)
    b.BackgroundColor3 = Color3.fromRGB(120,0,0)
    b.TextColor3 = Color3.new(1,1,1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 15
    b.Text = name
    b.Parent = frame
    Instance.new("UICorner",b)
    return b
end

local play = createButton("SIX SEVEN: ATIVAR",60)
local stop = createButton("DESATIVAR",110)

local status = Instance.new("TextLabel")
status.Size = UDim2.new(1,0,0,25)
status.Position = UDim2.new(0,0,0,160)
status.BackgroundTransparency = 1
status.Text = "STATUS: AGUARDANDO"
status.TextColor3 = Color3.new(1,1,1)
status.TextSize = 12
status.Parent = frame

-- Coloque aqui o ID de uma animação
-- autorizada para seu próprio jogo.
local ANIMATION_ID = ""

local track

play.MouseButton1Click:Connect(function()
    local character = player.Character
    if not character then return end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if not humanoid then return end

    if ANIMATION_ID == "" then
        status.Text = "CONFIGURE O ID DA ANIMAÇÃO"
        return
    end

    local animator = humanoid:FindFirstChildOfClass("Animator")
    if not animator then
        animator = Instance.new("Animator",humanoid)
    end

    local animation = Instance.new("Animation")
    animation.AnimationId = "rbxassetid://" .. ANIMATION_ID

    track = animator:LoadAnimation(animation)
    track:Play()

    status.Text = "SIX SEVEN ATIVO!"
end)

stop.MouseButton1Click:Connect(function()
    if track then
        track:Stop()
        track = nil
    end
    status.Text = "SIX SEVEN DESATIVADO"
end)

local close = Instance.new("TextButton")
close.Size = UDim2.new(0,30,0,30)
close.Position = UDim2.new(1,-34,0,5)
close.Text = "X"
close.TextColor3 = Color3.new(1,1,1)
close.BackgroundColor3 = Color3.fromRGB(80,0,0)
close.Parent = frame

close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)
