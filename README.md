--// Criado por ChatGPT - GUI para Códigos Anime Eternal (09/2025)

-- Lista de códigos ativos
local codigos = {
    "39KRecordCcu", "DungeonQuickFix", "Update14", "170KLikes", "50MVisits",
    "390KFav", "395KFav", "Update13P3", "165KLikes", "375KFav", "380KFav",
    "385KFav", "Online36K", "37KPlayersOn", "38KRecord", "370KFav", "50K",
    "160KLikes", "IWantKey", "1GhoulKeyNoMore", "Update13P2", "350KFav", "360KFav"
}

-- Função para copiar texto para a área de transferência
local function copiarCodigo(codigo)
    if setclipboard then
        setclipboard(codigo)
    elseif toclipboard then
        toclipboard(codigo)
    else
        warn("Seu executor não suporta copiar para a área de transferência!")
    end
end

-- Criação do GUI principal
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.Name = "AnimeEternalCodes"

-- Frame principal
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 300, 0, 400)
MainFrame.Position = UDim2.new(0.35, 0, 0.2, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui
MainFrame.Active = true
MainFrame.Draggable = true -- Torna a GUI arrastável

-- Título
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 35)
Title.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Title.Text = "Códigos Anime Eternal"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 16
Title.Parent = MainFrame

-- ScrollingFrame para rolar os códigos
local Scroll = Instance.new("ScrollingFrame")
Scroll.Size = UDim2.new(1, -10, 1, -45)
Scroll.Position = UDim2.new(0, 5, 0, 40)
Scroll.CanvasSize = UDim2.new(0, 0, 0, #codigos * 40)
Scroll.ScrollBarThickness = 6
Scroll.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Scroll.BorderSizePixel = 0
Scroll.Parent = MainFrame

-- Criando botões para cada código
for i, codigo in ipairs(codigos) do
    -- Botão principal com o texto do código
    local CodeButton = Instance.new("TextButton")
    CodeButton.Size = UDim2.new(0.7, 0, 0, 30)
    CodeButton.Position = UDim2.new(0, 5, 0, (i - 1) * 40)
    CodeButton.Text = codigo
    CodeButton.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    CodeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    CodeButton.Font = Enum.Font.Gotham
    CodeButton.TextSize = 14
    CodeButton.Parent = Scroll

    -- Botão "Copiar"
    local CopyButton = Instance.new("TextButton")
    CopyButton.Size = UDim2.new(0.25, 0, 0, 30)
    CopyButton.Position = UDim2.new(0.72, 0, 0, (i - 1) * 40)
    CopyButton.Text = "Copiar"
    CopyButton.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
    CopyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    CopyButton.Font = Enum.Font.GothamBold
    CopyButton.TextSize = 14
    CopyButton.Parent = Scroll

    -- Ação de copiar
    CopyButton.MouseButton1Click:Connect(function()
        copiarCodigo(codigo)
        CopyButton.Text = "Copiado!"
        task.wait(1.5)
        CopyButton.Text = "Copiar"
    end)
end

-- Botão para fechar a GUI
local CloseButton = Instance.new("TextButton")
CloseButton.Size = UDim2.new(0, 25, 0, 25)
CloseButton.Position = UDim2.new(1, -30, 0, 5)
CloseButton.Text = "X"
CloseButton.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.Font = Enum.Font.GothamBold
CloseButton.TextSize = 16
CloseButton.Parent = MainFrame

CloseButton.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)
