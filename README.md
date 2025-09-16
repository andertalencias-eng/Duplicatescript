-- Teleport para servidor privado (cliente / executor)
local TeleportService = game:GetService("TeleportService")
local Players = game:GetService("Players")

local PLACE_ID = 109983668079237  -- Steal a Brainrot
-- ✅ SEM o "&" no final!
local RESERVED_SERVER_CODE = "5dfd9905d1b6ca40ba9a4067ab212f42"

-- OU cole a URL completa do share
local SHARE_URL = "https://www.roblox.com/share?code=5dfd9905d1b6ca40ba9a4067ab212f42&type=Server"

local function extractCodeFromShare(url)
    if not url or url == "" then return nil end
    local code = string.match(url, "[?&]code=([%w%-]+)")
    return code
end

local code = RESERVED_SERVER_CODE
if (not code or code == "") then
    code = extractCodeFromShare(SHARE_URL)
end

if not code or code == "" then
    warn("Nenhum reserved server code fornecido. Coloque o código em RESERVED_SERVER_CODE ou SHARE_URL.")
    return
end

local success, err = pcall(function()
    TeleportService:TeleportToPlaceInstance(PLACE_ID, code, Players.LocalPlayer)
end)

if not success then
    warn("Falha ao tentar teleportar: "..tostring(err))
else
    print("Tentando teleportar para o servidor privado... (code:", code, ")")
end
