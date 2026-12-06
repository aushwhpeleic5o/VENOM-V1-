-- =========================================
--   VENOM V1
-- =========================================
local NOMBRE       = "VENOM V1"
local KEY_CORRECTA = "VENOM V1"
local URL          = "https://raw.githubusercontent.com/nexvyrr/MurderMystery2/refs/heads/main/7dui"
local WHATSAPP_URL = "https://whatsapp.com/channel/0029Vb9fgMaA89MfPPnKiS0p"

local Players = game:GetService("Players")
local pg = Players.LocalPlayer:WaitForChild("PlayerGui")

local padres = {pg}
local ok, hui = pcall(function() return gethui() end)
if ok and hui then table.insert(padres, hui) end

local REEMPLAZOS = {
    { "Open Window", "abre VENOM V1" },
    { "open window", "abre VENOM V1" },
    { "OPEN WINDOW", "abre VENOM V1" },
    { "Nexvyr and SUPREM", NOMBRE },
    { "nexvyr and suprem", NOMBRE },
    { "NEXVYR AND SUPREM", NOMBRE },
    { "Nexvjr and SUPREM", NOMBRE },
    { "nexvjr and suprem", NOMBRE },
    { "OpenHub",  NOMBRE },
    { "openhub",  NOMBRE },
    { "OPENHUB",  NOMBRE },
    { "Nexvjr",   NOMBRE },
    { "nexvjr",   NOMBRE },
    { "NEXVJR",   NOMBRE },
    { "Nexvyr",   NOMBRE },
    { "nexvyr",   NOMBRE },
    { "NEXVYR",   NOMBRE },
    { "suprem",   NOMBRE },
    { "Suprem",   NOMBRE },
    { "SUPREM",   NOMBRE },
    { "Jos1k",    NOMBRE },
    { "jos1k",    NOMBRE },
    { "JOS1K",    NOMBRE },
    { "Discord",  "WhatsApp" },
    { "discord",  "WhatsApp" },
    { "DISCORD",  "WhatsApp" },
}

local function limpiarTexto(txt)
    if type(txt) ~= "string" or txt == "" then return txt end
    local res = txt:gsub("https?://discord%.com/invite/[%w%-_]+", WHATSAPP_URL)
    res = res:gsub("https?://discord%.gg/[%w%-_]+", WHATSAPP_URL)
    res = res:gsub("https?://discordapp%.com/invite/[%w%-_]+", WHATSAPP_URL)
    for _, par in ipairs(REEMPLAZOS) do
        local patron = par[1]:gsub("%p", "%%%0")
        res = res:gsub(patron, par[2])
    end
    return res
end

local function interceptarPortapapeles()
    local function corregir(val)
        if type(val) ~= "string" then return val end
        local out = limpiarTexto(val)
        if out:find("discord", 1, true) or out:find("http", 1, true) and out:find("0029Vb9fgMaA89MfPPnKiS0p", 1, true) == nil and out:lower():find("discord") then
            return WHATSAPP_URL
        end
        return out
    end

    local origSet = rawget(_G, "setclipboard") or (type(setclipboard) == "function" and setclipboard)
    if type(origSet) == "function" then
        local envSet = function(texto, ...)
            return origSet(corregir(texto), ...)
        end
        pcall(function() setclipboard = envSet end)
        pcall(function() rawset(_G, "setclipboard", envSet) end)
        pcall(function() if getgenv then getgenv().setclipboard = envSet end end)
    end

    local origTo = rawget(_G, "toclipboard") or (type(toclipboard) == "function" and toclipboard)
    if type(origTo) == "function" then
        local envTo = function(texto, ...)
            return origTo(corregir(texto), ...)
        end
        pcall(function() toclipboard = envTo end)
        pcall(function() rawset(_G, "toclipboard", envTo) end)
        pcall(function() if getgenv then getgenv().toclipboard = envTo end end)
    end
end

local vistos = {}
for _, p in ipairs(padres) do
    for _, g in ipairs(p:GetChildren()) do vistos[g] = true end
end

local function aplicar(o)
    if (o:IsA("TextLabel") or o:IsA("TextButton") or o:IsA("TextBox")) and o.Text ~= "" then
        local limpio = limpiarTexto(o.Text)
        if limpio ~= o.Text then
            o.Text = limpio
        elseif o.TextScaled or o.TextSize >= 18 then
            o.Text = NOMBRE
        end
        if o:IsA("TextBox") and o.PlaceholderText ~= "" then
            o.PlaceholderText = limpiarTexto(o.PlaceholderText)
        end
    end
    local nm = o.Name
    if nm and nm ~= "" then
        local nuevoNombre = limpiarTexto(nm)
        if nuevoNombre ~= nm then
            pcall(function() o.Name = nuevoNombre end)
        end
    end
end

local function renombrar(gui)
    if vistos[gui] then return end
    vistos[gui] = true
    pcall(function() gui.Name = limpiarTexto(gui.Name) end)

    for _, d in ipairs(gui:GetDescendants()) do pcall(aplicar, d) end

    gui.DescendantAdded:Connect(function(d)
        task.wait(0.2)
        pcall(aplicar, d)
    end)
end

for _, p in ipairs(padres) do
    p.ChildAdded:Connect(renombrar)
end

local function iniciarScript()
    interceptarPortapapeles()

    local okGet, fuente = pcall(function()
        return game:HttpGet(URL)
    end)
    if not okGet or not fuente then
        warn("[" .. NOMBRE .. "] No se pudo descargar el script.")
        return
    end

    local codigoParcheado = limpiarTexto(fuente)
    local fn, err = loadstring(codigoParcheado)
    if not fn then
        warn("[" .. NOMBRE .. "] Error de sintaxis: " .. tostring(err))
        return
    end
    fn()
end

local function pedirKey()
    local gui = Instance.new("ScreenGui")
    gui.Name = "VENOM_V1_KeySystem"
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    pcall(function() gui.Parent = gethui() end)
    if not gui.Parent then
        pcall(function() gui.Parent = game:GetService("CoreGui") end)
    end
    if not gui.Parent then
        gui.Parent = pg
    end

    local frame = Instance.new("Frame")
    frame.Size = UDim2.fromOffset(320, 195)
    frame.Position = UDim2.fromScale(0.5, 0.5)
    frame.AnchorPoint = Vector2.new(0.5, 0.5)
    frame.BackgroundColor3 = Color3.fromRGB(16, 16, 22)
    frame.BorderSizePixel = 0
    frame.Active = true
    frame.Draggable = true
    frame.Parent = gui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 10)
    corner.Parent = frame

    local stroke = Instance.new("UIStroke")
    stroke.Color = Color3.fromRGB(120, 60, 210)
    stroke.Thickness = 1.5
    stroke.Parent = frame

    local titulo = Instance.new("TextLabel")
    titulo.Size = UDim2.new(1, -24, 0, 32)
    titulo.Position = UDim2.fromOffset(12, 12)
    titulo.BackgroundTransparency = 1
    titulo.Text = NOMBRE
    titulo.TextColor3 = Color3.fromRGB(205, 160, 255)
    titulo.Font = Enum.Font.GothamBlack
    titulo.TextSize = 20
    titulo.TextXAlignment = Enum.TextXAlignment.Left
    titulo.Parent = frame

    local sub = Instance.new("TextLabel")
    sub.Size = UDim2.new(1, -24, 0, 18)
    sub.Position = UDim2.fromOffset(12, 42)
    sub.BackgroundTransparency = 1
    sub.Text = "Ingresa la key para continuar"
    sub.TextColor3 = Color3.fromRGB(150, 150, 170)
    sub.Font = Enum.Font.Gotham
    sub.TextSize = 12
    sub.TextXAlignment = Enum.TextXAlignment.Left
    sub.Parent = frame

    local caja = Instance.new("TextBox")
    caja.Size = UDim2.new(1, -24, 0, 36)
    caja.Position = UDim2.fromOffset(12, 68)
    caja.BackgroundColor3 = Color3.fromRGB(28, 28, 38)
    caja.BorderSizePixel = 0
    caja.Text = ""
    caja.PlaceholderText = "Escribe la key..."
    caja.PlaceholderColor3 = Color3.fromRGB(110, 110, 130)
    caja.TextColor3 = Color3.fromRGB(240, 240, 250)
    caja.Font = Enum.Font.GothamMedium
    caja.TextSize = 14
    caja.ClearTextOnFocus = false
    caja.Parent = frame

    local btnVerificar = Instance.new("TextButton")
    btnVerificar.Size = UDim2.new(0.5, -16, 0, 34)
    btnVerificar.Position = UDim2.fromOffset(12, 114)
    btnVerificar.BackgroundColor3 = Color3.fromRGB(120, 60, 210)
    btnVerificar.BorderSizePixel = 0
    btnVerificar.Text = "Verificar"
    btnVerificar.TextColor3 = Color3.new(1, 1, 1)
    btnVerificar.Font = Enum.Font.GothamBold
    btnVerificar.TextSize = 13
    btnVerificar.Parent = frame

    local btnWa = Instance.new("TextButton")
    btnWa.Size = UDim2.new(0.5, -16, 0, 34)
    btnWa.Position = UDim2.new(0.5, 4, 0, 114)
    btnWa.BackgroundColor3 = Color3.fromRGB(30, 88, 54)
    btnWa.BorderSizePixel = 0
    btnWa.Text = "WhatsApp"
    btnWa.TextColor3 = Color3.fromRGB(200, 255, 220)
    btnWa.Font = Enum.Font.GothamBold
    btnWa.TextSize = 13
    btnWa.Parent = frame

    local estado = Instance.new("TextLabel")
    estado.Size = UDim2.new(1, -24, 0, 18)
    estado.Position = UDim2.fromOffset(12, 158)
    estado.BackgroundTransparency = 1
    estado.Text = ""
    estado.TextColor3 = Color3.fromRGB(245, 95, 95)
    estado.Font = Enum.Font.Gotham
    estado.TextSize = 11
    estado.TextXAlignment = Enum.TextXAlignment.Left
    estado.Parent = frame

    btnWa.MouseButton1Click:Connect(function()
        local copiado = false
        if typeof(setclipboard) == "function" then
            copiado = pcall(setclipboard, WHATSAPP_URL)
        elseif typeof(toclipboard) == "function" then
            copiado = pcall(toclipboard, WHATSAPP_URL)
        end
        estado.TextColor3 = Color3.fromRGB(130, 240, 170)
        estado.Text = copiado and "Enlace de WhatsApp copiado" or WHATSAPP_URL
    end)

    local function validar()
        local entrada = tostring(caja.Text):gsub("^%s+", ""):gsub("%s+$", ""):lower()
        if entrada == KEY_CORRECTA:lower() then
            gui:Destroy()
            iniciarScript()
        else
            estado.TextColor3 = Color3.fromRGB(245, 95, 95)
            estado.Text = "Key incorrecta"
            caja.Text = ""
        end
    end

    btnVerificar.MouseButton1Click:Connect(validar)
    caja.FocusLost:Connect(function(enter)
        if enter then validar() end
    end)
end

pedirKey()
