-- LocalScript (cole em StarterGui ou StarterPlayerScripts)
-- Atualizado: botão centralizado no meio do painel e borda azul no frame principal.
-- Duplica localmente: Workspace.Bases.Base1.Slots.Slot1
-- Português

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Aparência / layout
local FRAME_W, FRAME_H = 360, 110
local TOP_PADDING = 48
local BG_COLOR = Color3.fromRGB(28, 28, 28)
local ACCENT = Color3.fromRGB(45, 120, 255)      -- cor azul (acento)
local ACCENT_HOVER = Color3.fromRGB(65, 150, 255)
local TEXT_COLOR = Color3.fromRGB(235, 235, 235)

-- Cria ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "DNScriptsGui"
screenGui.ResetOnSpawn = false
screenGui.DisplayOrder = 50
screenGui.Parent = playerGui

-- Posicionamento inicial centralizado horizontalmente
local cam = workspace.CurrentCamera
local vp = cam and cam.ViewportSize or Vector2.new(800, 600)
local initialX = math.floor((vp.X - FRAME_W) / 2)

-- Frame principal (sem sombra)
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, FRAME_W, 0, FRAME_H)
mainFrame.Position = UDim2.new(0, initialX, 0, TOP_PADDING)
mainFrame.BackgroundColor3 = BG_COLOR
mainFrame.BorderSizePixel = 0
mainFrame.ZIndex = 2
mainFrame.Parent = screenGui

local mainCorner = Instance.new("UICorner", mainFrame)
mainCorner.CornerRadius = UDim.new(0, 8)

-- Borda azul no frame principal
local mainBorder = Instance.new("UIStroke", mainFrame)
mainBorder.Color = ACCENT
mainBorder.Thickness = 2
mainBorder.Transparency = 0
mainBorder.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

-- TopBar (arrastar) com ícone pequeno
local topBar = Instance.new("Frame")
topBar.Name = "TopBar"
topBar.Size = UDim2.new(1, 0, 0, 36)
topBar.Position = UDim2.new(0, 0, 0, 0)
topBar.BackgroundTransparency = 1
topBar.Parent = mainFrame
topBar.ZIndex = 3

local logoFrame = Instance.new("Frame", topBar)
logoFrame.Name = "Logo"
logoFrame.Size = UDim2.new(0, 28, 0, 28)
logoFrame.Position = UDim2.new(0, 10, 0, 4)
logoFrame.BackgroundColor3 = ACCENT
logoFrame.ZIndex = 4
local logoCorner = Instance.new("UICorner", logoFrame)
logoCorner.CornerRadius = UDim.new(0, 6)

local logoText = Instance.new("TextLabel", logoFrame)
logoText.Size = UDim2.new(1, 0, 1, 0)
logoText.BackgroundTransparency = 1
logoText.Text = "IN"
logoText.Font = Enum.Font.GothamBold
logoText.TextSize = 14
logoText.TextColor3 = Color3.fromRGB(255, 255, 255)
logoText.ZIndex = 5

local title = Instance.new("TextLabel", topBar)
title.Name = "Title"
title.Size = UDim2.new(1, -120, 1, 0)
title.Position = UDim2.new(0, 48, 0, 0)
title.BackgroundTransparency = 1
title.Text = "Injection - Escape Tsunami"
title.TextColor3 = TEXT_COLOR
title.Font = Enum.Font.GothamSemibold
title.TextSize = 16
title.TextXAlignment = Enum.TextXAlignment.Left
title.ZIndex = 4

-- Botão minimizar
local minimizeBtn = Instance.new("TextButton", topBar)
minimizeBtn.Name = "Minimize"
minimizeBtn.Size = UDim2.new(0, 36, 0, 22)
minimizeBtn.Position = UDim2.new(1, -44, 0, 7)
minimizeBtn.Text = "—"
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.TextSize = 18
minimizeBtn.TextColor3 = Color3.fromRGB(220,220,220)
minimizeBtn.BackgroundTransparency = 0.12
minimizeBtn.BackgroundColor3 = Color3.fromRGB(50,50,50)
minimizeBtn.ZIndex = 5
local minCorner = Instance.new("UICorner", minimizeBtn)
minCorner.CornerRadius = UDim.new(0, 6)

-- Botão centralizado (no meio do painel)
local dupeButton = Instance.new("TextButton", mainFrame)
dupeButton.Name = "DupeButton"
dupeButton.Size = UDim2.new(0, 160, 0, 36)
dupeButton.AnchorPoint = Vector2.new(0.5, 0.5)      -- centraliza pela anchor
dupeButton.Position = UDim2.new(0.5, 0, 0.6, 0)     -- centro aproximado vertical (ajuste sutil)
dupeButton.BackgroundColor3 = ACCENT
dupeButton.Text = "Dupe Brainrot"
dupeButton.Font = Enum.Font.GothamBold
dupeButton.TextSize = 15
dupeButton.TextColor3 = Color3.fromRGB(255,255,255)
dupeButton.ZIndex = 4
dupeButton.AutoButtonColor = false

local dupeCorner = Instance.new("UICorner", dupeButton)
dupeCorner.CornerRadius = UDim.new(0, 6)

local dupeStroke = Instance.new("UIStroke", dupeButton)
dupeStroke.Color = Color3.fromRGB(30, 80, 190)
dupeStroke.Transparency = 0.5
dupeStroke.Thickness = 1

-- Loading overlay (full screen) - mostra apenas durante operação
local loadingFrame = Instance.new("Frame")
loadingFrame.Name = "LoadingFrame"
loadingFrame.Size = UDim2.new(1, 0, 1, 0)
loadingFrame.Position = UDim2.new(0, 0, 0, 0)
loadingFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
loadingFrame.BackgroundTransparency = 0.55
loadingFrame.Visible = false
loadingFrame.Parent = screenGui
loadingFrame.ZIndex = 100

local loadingContainer = Instance.new("Frame", loadingFrame)
loadingContainer.Name = "LoadingContainer"
loadingContainer.Size = UDim2.new(0, 300, 0, 84)
loadingContainer.AnchorPoint = Vector2.new(0.5, 0.5)
loadingContainer.Position = UDim2.new(0.5, 0.5, 0.5, 0)
loadingContainer.BackgroundColor3 = BG_COLOR
loadingContainer.BorderSizePixel = 0
loadingContainer.ZIndex = 101

local containerCorner = Instance.new("UICorner", loadingContainer)
containerCorner.CornerRadius = UDim.new(0, 8)

local loadingLabel = Instance.new("TextLabel", loadingContainer)
loadingLabel.Name = "LoadingLabel"
loadingLabel.Size = UDim2.new(1, -24, 0, 28)
loadingLabel.Position = UDim2.new(0, 12, 0, 12)
loadingLabel.BackgroundTransparency = 1
loadingLabel.Text = "Carregando..."
loadingLabel.TextColor3 = Color3.fromRGB(235,235,235)
loadingLabel.Font = Enum.Font.Gotham
loadingLabel.TextSize = 15
loadingLabel.TextXAlignment = Enum.TextXAlignment.Left
loadingLabel.ZIndex = 102

local progressBg = Instance.new("Frame", loadingContainer)
progressBg.Name = "ProgressBg"
progressBg.Size = UDim2.new(0.9, 0, 0, 10)
progressBg.Position = UDim2.new(0.05, 0, 0, 48)
progressBg.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
progressBg.ZIndex = 102

local progressFill = Instance.new("Frame", progressBg)
progressFill.Name = "ProgressFill"
progressFill.Size = UDim2.new(0, 0, 1, 0)
progressFill.Position = UDim2.new(0,0,0,0)
progressFill.BackgroundColor3 = ACCENT
progressFill.ZIndex = 103

local progressBgCorner = Instance.new("UICorner", progressBg)
progressBgCorner.CornerRadius = UDim.new(0, 6)
local fillCorner = Instance.new("UICorner", progressFill)
fillCorner.CornerRadius = UDim.new(0, 6)

-- Botão "mostrar" que aparece quando minimizado
local showButton
local function createShowButton()
    if showButton and showButton.Parent then return end
    showButton = Instance.new("TextButton")
    showButton.Name = "DNS_ShowButton"
    showButton.Size = UDim2.new(0, 44, 0, 44)
    showButton.Position = UDim2.new(0, 12, 0, 12)
    showButton.AnchorPoint = Vector2.new(0, 0)
    showButton.BackgroundColor3 = ACCENT
    showButton.Text = "Injection"
    showButton.Font = Enum.Font.GothamBold
    showButton.TextColor3 = Color3.fromRGB(255,255,255)
    showButton.TextSize = 16
    showButton.ZIndex = 100
    local corner = Instance.new("UICorner", showButton)
    corner.CornerRadius = UDim.new(0, 10)
    showButton.Parent = screenGui

    showButton.BackgroundTransparency = 1
    TweenService:Create(showButton, TweenInfo.new(0.18, Enum.EasingStyle.Quad), {BackgroundTransparency = 0}):Play()

    showButton.MouseButton1Click:Connect(function()
        mainFrame.Visible = true
        if showButton then
            showButton:Destroy()
            showButton = nil
        end
    end)
end

-- Função para duplicar Slot1 (LOCAL)
local function duplicateSlot1_local()
    local bases = workspace:FindFirstChild("Bases")
    if not bases then
        return false, "Não encontrou 'Bases' em Workspace."
    end
    local base1 = bases:FindFirstChild("Base1")
    if not base1 then
        return false, "Não encontrou 'Base1' em Bases."
    end
    local slotsFolder = base1:FindFirstChild("Slots")
    if not slotsFolder then
        return false, "Não encontrou 'Slots' em Base1."
    end
    local slot1 = slotsFolder:FindFirstChild("Slot1")
    if not slot1 then
        return false, "Não encontrou 'Slot1' em Slots."
    end

    local ok, err = pcall(function()
        local clone = slot1:Clone()
        clone.Name = slot1.Name .. "_dupe_local_" .. tostring(math.random(1000,9999))
        clone.Parent = slotsFolder
    end)

    if not ok then
        return false, tostring(err)
    end

    return true
end

-- Utilitário para ativar/desativar botão com tween
local function setButtonEnabled(btn, enabled)
    btn.AutoButtonColor = enabled
    btn.Active = enabled
    if enabled then
        TweenService:Create(btn, TweenInfo.new(0.12), {BackgroundColor3 = ACCENT}):Play()
    else
        TweenService:Create(btn, TweenInfo.new(0.12), {BackgroundColor3 = Color3.fromRGB(90,90,90)}):Play()
    end
end

-- Hover animation
dupeButton.MouseEnter:Connect(function()
    if dupeButton.Active then
        TweenService:Create(dupeButton, TweenInfo.new(0.12, Enum.EasingStyle.Quad), {BackgroundColor3 = ACCENT_HOVER}):Play()
    end
end)
dupeButton.MouseLeave:Connect(function()
    if dupeButton.Active then
        TweenService:Create(dupeButton, TweenInfo.new(0.12, Enum.EasingStyle.Quad), {BackgroundColor3 = ACCENT}):Play()
    end
end)

-- Handler do botão Dupe
dupeButton.MouseButton1Click:Connect(function()
    setButtonEnabled(dupeButton, false)
    loadingFrame.Visible = true
    loadingLabel.Text = "Carregando..."
    progressFill.Size = UDim2.new(0, 0, 1, 0)

    local tween = TweenService:Create(progressFill, TweenInfo.new(1.1, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Size = UDim2.new(1, 0, 1, 0)})
    tween:Play()

    local success, err = duplicateSlot1_local()
    if success then
        loadingLabel.Text = "Concluído!"
    else
        loadingLabel.Text = "Erro: " .. tostring(err)
    end

    tween.Completed:Wait()
    wait(0.45)
    loadingFrame.Visible = false

    setButtonEnabled(dupeButton, true)
end)

-- Minimizar
minimizeBtn.MouseButton1Click:Connect(function()
    mainFrame.Visible = false
    createShowButton()
end)

-- Dragging (arrastar pelo topBar) - usa offsets absolutos, funciona para mouse e toque
local dragging = false
local dragStart = nil
local startPos = nil

topBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = Vector2.new(mainFrame.Position.X.Offset, mainFrame.Position.Y.Offset)
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
                -- clamp final dentro da viewport
                local cam = workspace.CurrentCamera
                local vp2 = cam and cam.ViewportSize or Vector2.new(800,600)
                local fw, fh = mainFrame.AbsoluteSize.X, mainFrame.AbsoluteSize.Y
                local clampedX = math.clamp(mainFrame.Position.X.Offset, 0, math.max(0, vp2.X - fw))
                local clampedY = math.clamp(mainFrame.Position.Y.Offset, 0, math.max(0, vp2.Y - fh))
                mainFrame.Position = UDim2.new(0, clampedX, 0, clampedY)
            end
        end)
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local current = input.Position
        local delta = current - dragStart
        local newX = startPos.X + delta.X
        local newY = startPos.Y + delta.Y
        -- clamp durante o arraste
        local cam = workspace.CurrentCamera
        local vp2 = cam and cam.ViewportSize or Vector2.new(800,600)
        local fw, fh = mainFrame.AbsoluteSize.X, mainFrame.AbsoluteSize.Y
        local clampedX = math.clamp(newX, 0, math.max(0, vp2.X - fw))
        local clampedY = math.clamp(newY, 0, math.max(0, vp2.Y - fh))
        mainFrame.Position = UDim2.new(0, clampedX, 0, clampedY)
    end
end)

-- Evita que textos estiquem elementos
title.ClipsDescendants = true

-- FIM
