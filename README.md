-- Serviços
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- Controle
local ESP_ATIVO = false
local MINIMIZADO = false
local ESPs = {}

---------------------------------------------------
-- FUNÇÕES ESP
---------------------------------------------------

local function criarESP(player)
	if player == LocalPlayer then return end
	if not player.Character then return end

	local char = player.Character
	local hrp = char:FindFirstChild("HumanoidRootPart")
	if not hrp then return end

	local highlight = Instance.new("Highlight")
	highlight.FillColor = Color3.fromRGB(255, 0, 0)
	highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
	highlight.FillTransparency = 0.5
	highlight.Adornee = char
	highlight.Parent = char

	local box = Instance.new("BoxHandleAdornment")
	box.Adornee = hrp
	box.Size = Vector3.new(4, 6, 2)
	box.Color3 = Color3.fromRGB(255, 0, 0)
	box.Transparency = 0.5
	box.AlwaysOnTop = true
	box.ZIndex = 10
	box.Parent = hrp

	ESPs[player] = {highlight, box}
end

local function removerESP(player)
	if ESPs[player] then
		for _, v in ipairs(ESPs[player]) do
			if v then v:Destroy() end
		end
		ESPs[player] = nil
	end
end

local function ativarESP()
	for _, p in ipairs(Players:GetPlayers()) do
		criarESP(p)
	end
end

local function desativarESP()
	for p, _ in pairs(ESPs) do
		removerESP(p)
	end
end

---------------------------------------------------
-- PLAYER JOIN
---------------------------------------------------

Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(function()
		if ESP_ATIVO then
			task.wait(1)
			criarESP(player)
		end
	end)
end)

---------------------------------------------------
-- INTERFACE
---------------------------------------------------

local gui = Instance.new("ScreenGui", LocalPlayer:WaitForChild("PlayerGui"))
gui.ResetOnSpawn = false

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 180, 0, 100)
frame.Position = UDim2.new(0, 20, 0, 200)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
frame.BorderSizePixel = 0

Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

-- Título
local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1, -30, 0, 30)
title.Position = UDim2.new(0, 10, 0, 0)
title.BackgroundTransparency = 1
title.Text = "ESP - Blind Shot"
title.TextColor3 = Color3.new(1,1,1)
title.Font = Enum.Font.GothamBold
title.TextSize = 14
title.TextXAlignment = Left

-- Botão minimizar
local minimize = Instance.new("TextButton", frame)
minimize.Size = UDim2.new(0, 30, 0, 30)
minimize.Position = UDim2.new(1, -30, 0, 0)
minimize.Text = "-"
minimize.BackgroundTransparency = 1
minimize.TextColor3 = Color3.new(1,1,1)
minimize.Font = Enum.Font.GothamBold
minimize.TextSize = 18

-- Botão ESP
local button = Instance.new("TextButton", frame)
button.Size = UDim2.new(0.8, 0, 0, 35)
button.Position = UDim2.new(0.1, 0, 0.5, 0)
button.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
button.Text = "DESLIGADO"
button.TextColor3 = Color3.new(1,1,1)
button.Font = Enum.Font.GothamBold
button.TextSize = 14

Instance.new("UICorner", button).CornerRadius = UDim.new(0, 8)

---------------------------------------------------
-- BOTÕES
---------------------------------------------------

button.MouseButton1Click:Connect(function()
	ESP_ATIVO = not ESP_ATIVO

	if ESP_ATIVO then
		button.Text = "LIGADO"
		button.BackgroundColor3 = Color3.fromRGB(50, 180, 50)
		ativarESP()
	else
		button.Text = "DESLIGADO"
		button.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
		desativarESP()
	end
end)

minimize.MouseButton1Click:Connect(function()
	MINIMIZADO = not MINIMIZADO

	if MINIMIZADO then
		frame.Size = UDim2.new(0, 180, 0, 30)
		button.Visible = false
		minimize.Text = "+"
	else
		frame.Size = UDim2.new(0, 180, 0, 100)
		button.Visible = true
		minimize.Text = "-"
	end
end)-- Serviços
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- Controle
local ESP_ATIVO = false
local MINIMIZADO = false
local ESPs = {}

---------------------------------------------------
-- FUNÇÕES ESP
---------------------------------------------------

local function criarESP(player)
	if player == LocalPlayer then return end
	if not player.Character then return end

	local char = player.Character
	local hrp = char:FindFirstChild("HumanoidRootPart")
	if not hrp then return end

	local highlight = Instance.new("Highlight")
	highlight.FillColor = Color3.fromRGB(255, 0, 0)
	highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
	highlight.FillTransparency = 0.5
	highlight.Adornee = char
	highlight.Parent = char

	local box = Instance.new("BoxHandleAdornment")
	box.Adornee = hrp
	box.Size = Vector3.new(4, 6, 2)
	box.Color3 = Color3.fromRGB(255, 0, 0)
	box.Transparency = 0.5
	box.AlwaysOnTop = true
	box.ZIndex = 10
	box.Parent = hrp

	ESPs[player] = {highlight, box}
end

local function removerESP(player)
	if ESPs[player] then
		for _, v in ipairs(ESPs[player]) do
			if v then v:Destroy() end
		end
		ESPs[player] = nil
	end
end

local function ativarESP()
	for _, p in ipairs(Players:GetPlayers()) do
		criarESP(p)
	end
end

local function desativarESP()
	for p, _ in pairs(ESPs) do
		removerESP(p)
	end
end

---------------------------------------------------
-- PLAYER JOIN
---------------------------------------------------

Players.PlayerAdded:Connect(function(player)
	player.CharacterAdded:Connect(function()
		if ESP_ATIVO then
			task.wait(1)
			criarESP(player)
		end
	end)
end)

---------------------------------------------------
-- INTERFACE
---------------------------------------------------

local gui = Instance.new("ScreenGui", LocalPlayer:WaitForChild("PlayerGui"))
gui.ResetOnSpawn = false

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 180, 0, 100)
frame.Position = UDim2.new(0, 20, 0, 200)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
frame.BorderSizePixel = 0

Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

-- Título
local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1, -30, 0, 30)
title.Position = UDim2.new(0, 10, 0, 0)
title.BackgroundTransparency = 1
title.Text = "ESP - Blind Shot"
title.TextColor3 = Color3.new(1,1,1)
title.Font = Enum.Font.GothamBold
title.TextSize = 14
title.TextXAlignment = Left

-- Botão minimizar
local minimize = Instance.new("TextButton", frame)
minimize.Size = UDim2.new(0, 30, 0, 30)
minimize.Position = UDim2.new(1, -30, 0, 0)
minimize.Text = "-"
minimize.BackgroundTransparency = 1
minimize.TextColor3 = Color3.new(1,1,1)
minimize.Font = Enum.Font.GothamBold
minimize.TextSize = 18

-- Botão ESP
local button = Instance.new("TextButton", frame)
button.Size = UDim2.new(0.8, 0, 0, 35)
button.Position = UDim2.new(0.1, 0, 0.5, 0)
button.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
button.Text = "DESLIGADO"
button.TextColor3 = Color3.new(1,1,1)
button.Font = Enum.Font.GothamBold
button.TextSize = 14

Instance.new("UICorner", button).CornerRadius = UDim.new(0, 8)

---------------------------------------------------
-- BOTÕES
---------------------------------------------------

button.MouseButton1Click:Connect(function()
	ESP_ATIVO = not ESP_ATIVO

	if ESP_ATIVO then
		button.Text = "LIGADO"
		button.BackgroundColor3 = Color3.fromRGB(50, 180, 50)
		ativarESP()
	else
		button.Text = "DESLIGADO"
		button.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
		desativarESP()
	end
end)

minimize.MouseButton1Click:Connect(function()
	MINIMIZADO = not MINIMIZADO

	if MINIMIZADO then
		frame.Size = UDim2.new(0, 180, 0, 30)
		button.Visible = false
		minimize.Text = "+"
	else
		frame.Size = UDim2.new(0, 180, 0, 100)
		button.Visible = true
		minimize.Text = "-"
	end
end)
