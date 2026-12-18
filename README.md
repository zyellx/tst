local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TeleportService = game:GetService("TeleportService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local DELAY = 0.4
local ALTURA = 2
local DISTANCIA_AMIGO = 5.3
local nomes = {Gift = true, Gifts = true, Gifts = true}

if _G.GiftsHubCleanup then pcall(_G.GiftsHubCleanup) end
local anterior = playerGui:FindFirstChild("GiftsHub") or playerGui:FindFirstChild("GiftHubV2")
if anterior then anterior:Destroy() end

local tpAtivo, espAtivo, amigoAtivo, fechado = false, false, false, false
local conexoes, highlights, colisoesOriginais = {}, {}, {}
local gui
local function conectar(sinal, callback)
local c = sinal:Connect(callback)
table.insert(conexoes, c)
return c
end
local function ehGifts(obj)
return nomes[obj.Name:lower()] == true
end
local function obterParte(obj)
if obj:IsA("BasePart") then return obj end
if obj:IsA("Model") then
return obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart", true)
end
end
local function encontrarGifts()
local lista = {}
for _, obj in ipairs(Workspace:GetDescendants()) do
if ehGifts(obj) and obterParte(obj) then table.insert(lista, obj) end
end
return lista
end
local function restaurarColisoes()
for parte, original in pairs(colisoesOriginais) do
if parte.Parent then parte.CanCollide = original end
colisoesOriginais[parte] = nil
end
end
local function removerESP()
for obj, dados in pairs(highlights) do
if dados.highlight then dados.highlight:Destroy() end
if dados.billboard then dados.billboard:Destroy() end
highlights[obj] = nil
end
end
local function criarESP(obj)
if not espAtivo or not obj.Parent or highlights[obj] then return end
local parte = obterParte(obj)
if not parte then return end
local highlight = Instance.new("Highlight")
highlight.Name = "GiftsESP"
highlight.Adornee = obj
highlight.FillColor = Color3.fromRGB(0, 255, 100)
highlight.OutlineColor = Color3.new(1, 1, 1)
highlight.FillTransparency = 0.5
highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
highlight.Parent = obj
local billboard = Instance.new("BillboardGui")
billboard.Name = "GiftsLabel"
billboard.Adornee = parte
billboard.Size = UDim2.fromOffset(140, 45)
billboard.StudsOffset = Vector3.new(0, 3, 0)
billboard.AlwaysOnTop = true
billboard.MaxDistance = 100000
billboard.Parent = obj
local texto = Instance.new("TextLabel")
texto.Size = UDim2.fromScale(1, 1)
texto.BackgroundTransparency = 1
texto.TextColor3 = Color3.fromRGB(0, 255, 100)
texto.TextStrokeTransparency = 0
texto.TextScaled = true
texto.Font = Enum.Font.GothamBold
texto.Text = "Gifts"
texto.Parent = billboard
highlights[obj] = {highlight = highlight, billboard = billboard}
task.spawn(function()
while not fechado and espAtivo and obj.Parent and billboard.Parent do
local char = player.Character
local root = char and char:FindFirstChild("HumanoidRootPart")
if root and parte.Parent then
texto.Text = string.format("Gifts\n%d studs", math.floor((root.Position - parte.Position).Magnitude))
end
task.wait(0.3)
end
end)
end
local function atualizarESP()
if espAtivo then
for _, obj in ipairs(encontrar Gifts()) do criarESP(obj) end
else
removerESP()
end
end
conectar(Workspace.DescendantAdded, function(obj)
if espAtivo and ehGift(obj) then task.defer(function() criarESP(obj) end) end
end)

conectar(RunService.Stepped, function()
if fechado then return end
local char = player.Character
if tpAtivo or amigoAtivo then
if char then
for _, parte in ipairs(char:GetDescendants()) do
if parte:IsA("BasePart") then
if colisoesOriginais[parte] == nil then
colisoesOriginais[parte] = parte.CanCollide
end
parte.CanCollide = false
end
end
end
elseif next(colisoesOriginais) then
restaurarColisoes()
end
end)
conectar(player.CharacterRemoving, restaurarColisoes)

local function teleportar(obj, modoAmigo)
local char = player.Character
local root = char and char:FindFirstChild("HumanoidRootPart")
local parte = obterParte(obj)
if not root or not parte or not parte.Parent then return end
root.AssemblyLinearVelocity = Vector3.zero
root.AssemblyAngularVelocity = Vector3.zero
local posicao = parte.Position
if modoAmigo then
local direcao = root.Position - posicao
direcao = Vector3.new(direcao.X, 0, direcao.Z)
direcao = direcao.Magnitude < 0.01 and Vector3.new(1, 0, 0) or direcao.Unit
local destino = posicao + direcao * DISTANCIA_AMIGO + Vector3.new(0, ALTURA, 0)
char:PivotTo(CFrame.lookAt(destino, Vector3.new(posicao.X, destino.Y, posicao.Z)))
else
char:PivotTo(CFrame.new(posicao + Vector3.new(0, ALTURA, 0)))
end
end

task.spawn(function()
local visitados = {}
while not fechado do
if tpAtivo or amigoAtivo then
local encontrou = false
for _, Gift in ipairs(encontrarGifts()) do
if fechado or (not tpAtivo and not amigoAtivo) then break end
if Gift.Parent and not visitados[Gift] then
visitados[Gift] = true
encontrou = true
teleportar(presente, amigoAtivo)
task.wait(DELAY)
end
end
if not encontrou then
visitados = {}
task.wait(0.2)
end
else
visitados = {}
task.wait(0.2)
end
end
end)

gui = Instance.new("ScreenGui")
gui.Name = "GiftHub"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = playerGui
local painel = Instance.new("Frame")
painel.Size = UDim2.fromOffset(290, 255)
painel.Position = UDim2.new(0.5, -145, 0.5, -127)
painel.BackgroundColor3 = Color3.fromRGB(24, 24, 32)
painel.BorderSizePixel = 0
painel.Parent = gui
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = painel
local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(125, 85, 220)
stroke.Thickness = 2
stroke.Parent = painel
local topo = Instance.new("Frame")
topo.Size = UDim2.new(1, 0, 0, 44)
topo.BackgroundColor3 = Color3.fromRGB(40, 32, 65)
topo.BorderSizePixel = 0
topo.Parent = painel
local topoCorner = Instance.new("UICorner")
topoCorner.CornerRadius = UDim.new(0, 12)
topoCorner.Parent = topo
local titulo = Instance.new("TextLabel")
titulo.Size = UDim2.new(1, -95, 1, 0)
titulo.Position = UDim2.fromOffset(12, 0)
titulo.BackgroundTransparency = 1
titulo.Text = "Gift HUB (drexx e gay)"
titulo.TextColor3 = Color3.new(1, 1, 1)
titulo.TextSize = 17
titulo.Font = Enum.Font.GothamBold
titulo.TextXAlignment = Enum.TextXAlignment.Left
titulo.Parent = topo
local function criarBotao(texto, pos, size, parent)
local botao = Instance.new("TextButton")
botao.Text = texto
botao.Position = pos
botao.Size = size
botao.BackgroundColor3 = Color3.fromRGB(65, 55, 85)
botao.TextColor3 = Color3.new(1, 1, 1)
botao.TextSize = 14
botao.Font = Enum.Font.GothamBold
botao.BorderSizePixel = 0
botao.Parent = parent
local canto = Instance.new("UICorner")
canto.CornerRadius = UDim.new(0, 8)
canto.Parent = botao
return botao
end
local minimizar = criarBotao("−", UDim2.new(1, -75, 0, 7), UDim2.fromOffset(30, 30), topo)
local fechar = criarBotao("X", UDim2.new(1, -38, 0, 7), UDim2.fromOffset(30, 30), topo)
fechar.BackgroundColor3 = Color3.fromRGB(175, 55, 65)
local conteudo = Instance.new("Frame")
conteudo.Size = UDim2.new(1, -20, 1, -54)
conteudo.Position = UDim2.fromOffset(10, 49)
conteudo.BackgroundTransparency = 1
conteudo.Parent = painel
local botaoTP = criarBotao("TP Gifts  [OFF]", UDim2.fromOffset(0, 4), UDim2.new(1, 0, 0, 45), conteudo)
local botaoESP = criarBotao("ESP Gifts  [OFF]", UDim2.fromOffset(0, 59), UDim2.new(1, 0, 0, 45), conteudo)
local botaoAmigo = criarBotao("Gift AMIGO  [OFF]", UDim2.fromOffset(0, 114), UDim2.new(1, 0, 0, 45), conteudo)
local info = Instance.new("TextLabel")
info.Size = UDim2.new(1, 0, 0, 30)
info.Position = UDim2.fromOffset(0, 164)
info.BackgroundTransparency = 1
info.Text = "Delay: 1s  |  Noclip automatico"
info.TextColor3 = Color3.fromRGB(170, 165, 190)
info.TextSize = 12
info.Font = Enum.Font.Gotham
info.Parent = conteudo
local function atualizarBotao(botao, nome, ativo)
botao.Text = nome .. (ativo and "  [ON]" or "  [OFF]")
botao.BackgroundColor3 = ativo and Color3.fromRGB(35, 145, 90) or Color3.fromRGB(65, 55, 85)
end
local function atualizarBotoes()
atualizarBotao(botaoTP, "TP Gifts", tpAtivo)
atualizarBotao(botaoESP, "ESP Gifts", espAtivo)
atualizarBotao(botaoAmigo, "Gift AMIGO", amigoAtivo)
end
conectar(botaoTP.MouseButton1Click, function()
tpAtivo = not tpAtivo
if tpAtivo then amigoAtivo = false end
atualizarBotoes()
end)
conectar(botaoESP.MouseButton1Click, function()
espAtivo = not espAtivo
atualizarESP()
atualizarBotoes()
end)
conectar(botaoAmigo.MouseButton1Click, function()
amigoAtivo = not amigoAtivo
if amigoAtivo then tpAtivo = false end
atualizarBotoes()
end)
local minimizado = false
conectar(minimizar.MouseButton1Click, function()
minimizado = not minimizado
conteudo.Visible = not minimizado
painel.Size = minimizado and UDim2.fromOffset(290, 44) or UDim2.fromOffset(290, 255)
minimizar.Text = minimizado and "+" or "−"
end)
local function limpar()
if fechado then return end
fechado = true
tpAtivo, espAtivo, amigoAtivo = false, false, false
restaurarColisoes()
removerESP()
for _, c in ipairs(conexoes) do c:Disconnect() end
table.clear(conexoes)
if gui then gui:Destroy() end
if _G.presenteHubCleanup == limpar then _G.presenteHubCleanup = nil end
end
_G.presenteCleanup = limpar
conectar(fechar.MouseButton1Click, limpar)

local arrastando, inicioMouse, inicioPosicao, entradaArraste = false, nil, nil, nil
conectar(topo.InputBegan, function(input)
if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then return end
local x = input.Position.X - topo.AbsolutePosition.X
if x > topo.AbsoluteSize.X - 85 then return end
arrastando = true
entradaArraste = input
inicioMouse = input.Position
inicioPosicao = painel.Position
end)
conectar(UserInputService.InputChanged, function(input)
if not arrastando or fechado then return end
if input.UserInputType ~= Enum.UserInputType.MouseMovement and input ~= entradaArraste then return end
local delta = input.Position - inicioMouse
painel.Position = UDim2.new(inicioPosicao.X.Scale, inicioPosicao.X.Offset + delta.X, inicioPosicao.Y.Scale, inicioPosicao.Y.Offset + delta.Y)
end)
conectar(UserInputService.InputEnded, function(input)
if input == entradaArraste or (entradaArraste and entradaArraste.UserInputType == Enum.UserInputType.MouseButton1 and input.UserInputType == Enum.UserInputType.MouseButton1) then
arrastando = false
entradaArraste = nil
end
end)
print(" presente cross underground carregado! Noclip automatico ativo durante o TP.")
