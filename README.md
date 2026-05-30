-- Script Open Source Roblox GUI
-- Criado para estudo e customização

-- Criando ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

-- Criando Frame principal
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 250, 0, 200)
mainFrame.Position = UDim2.new(0.3, 0, 0.3, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
mainFrame.BackgroundTransparency = 0.3
mainFrame.Parent = screenGui

-- Criando título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 30)
title.Text = "OpenSource GUI"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.BackgroundTransparency = 1
title.Parent = mainFrame

-- Função para criar SwitchButton
local function createSwitch(name, posY, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(0.8, 0, 0, 30)
    button.Position = UDim2.new(0.1, 0, 0, posY)
    button.Text = name .. ": OFF"
    button.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.Parent = mainFrame

    local state = false
    button.MouseButton1Click:Connect(function()
        state = not state
        button.Text = name .. (state and ": ON" or ": OFF")
        callback(state)
    end)
end

-- Criando Switch Fly
createSwitch("Fly", 40, function(state)
    if state then
        print("Fly ativado")
        -- Aqui você pode adicionar lógica de voo
    else
        print("Fly desativado")
    end
end)

-- Criando Switch Jump
createSwitch("Jump", 80, function(state)
    if state then
        print("Jump modificado")
        game.Players.LocalPlayer.Character.Humanoid.JumpPower = 100
    else
        game.Players.LocalPlayer.Character.Humanoid.JumpPower = 50
    end
end)

-- Campo para digitar valores
local inputBox = Instance.new("TextBox")
inputBox.Size = UDim2.new(0.8, 0, 0, 30)
inputBox.Position = UDim2.new(0.1, 0, 0, 130)
inputBox.PlaceholderText = "Digite valor (ex: 120)"
inputBox.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
inputBox.TextColor3 = Color3.fromRGB(255, 255, 255)
inputBox.Parent = mainFrame

inputBox.FocusLost:Connect(function()
    local value = tonumber(inputBox.Text)
    if value then
        game.Players.LocalPlayer.Character.Humanoid.JumpPower = value
        print("JumpPower ajustado para:", value)
    end
end)
