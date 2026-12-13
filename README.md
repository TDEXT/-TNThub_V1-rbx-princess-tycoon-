# ⚡ TNT Hub 🔥

A fast, modular **Luau** hub built around a sleek **Rayfield** interface (`440x290`) designed for target control, live chat automation, mid-air & world-space shape rendering, custom 3D text drawing, and dynamic admin management.

## 📋 Quick Copy Script

```lua
print("[TnT] Booting all-spots edition...")
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local TextChatService = game:GetService("TextChatService")
local LocalPlayer = Players.LocalPlayer

local Admins = { [LocalPlayer] = true }
local AdminForAll = false
local ActiveAuras = {}
local SpamThreads = {}
local highlightConnections = {}
local SelectedPlayer = nil
local CustomDrawText = "T"
local CreateRay = nil

local TEXT_CONFIG = {
	LetterScale = 22,
	LetterForwardOffset = 55,
	LetterHeightOffset = 14,
	BatchSize = 18,
	Spots = {
		{
			Pos = Vector3.new(53.89, 254.33, 451.29),
			Look = Vector3.new(0.162, 0.000, 0.987),
		},
	},
}

local GLYPHS = {
	["A"] = {"  ###  "," #   # ","#     #","#######","#     #","#     #","#     #"},
	["B"] = {"###### ","#     #","#     #","###### ","#     #","#     #","###### "},
	["C"] = {" ##### ","#     #","#      ","#      ","#      ","#     #"," ##### "},
	["D"] = {"###### ","#     #","#     #","#     #","#     #","#     #","###### "},
	["E"] = {"#######","#      ","#      ","#####  ","#      ","#      ","#######"},
	["F"] = {"#######","#      ","#      ","#####  ","#      ","#      ","#      "},
	["G"] = {" ##### ","#     #","#      ","#   ###","#     #","#     #"," ##### "},
	["H"] = {"#     #","#     #","#     #","#######","#     #","#     #","#     #"},
	["I"] = {"#######","   #   ","   #   ","   #   ","   #   ","   #   ","#######"},
	["J"] = {"  #####","     # ","     # ","#    # ","#    # "," ####  "},
	["K"] = {"#     #","#    # ","#  #   ","###    ","#  #   ","#    # ","#     #"},
	["L"] = {"#      ","#      ","#      ","#      ","#      ","#      ","#######"},
	["M"] = {"#     #","##   ##","# # # #","#  #  #","#     #","#     #","#     #"},
	["N"] = {"#     #","##    #","# #   #","#   # #","#   # #","#    ##","#     #"},
	["O"] = {" ##### ","#     #","#     #","#     #","#     #","#     #"," ##### "},
	["P"] = {"###### ","#     #","#     #","###### ","#      ","#      ","#      "},
	["Q"] = {" ##### ","#     #","#     #","#     #","# # # #","#  #  #"," #### #"},
	["R"] = {"###### ","#     #","#     #","###### ","#   #  ","#    # ","#     #"},
	["S"] = {" ##### ","#     #","#      "," ##### ","      #","#     #"," ##### "},
	["T"] = {"#######","   #   ","   #   ","   #   ","   #   ","   #   ","#######"},
	["U"] = {"#     #","#     #","#     #","#     #","#     #","#     #"," ##### "},
	["V"] = {"#     #","#     #","#     #","#     #"," #   # ","  # #  ","   #   "},
	["W"] = {"#     #","##   ##","# # # #","#  #  #","#     #","#     #","#     #"},
	["X"] = {"#     #"," #   # ","  # #  ","   #   ","  # #  "," #   # ","#     #"},
	["Y"] = {"#     #"," #   # ","  # #  ","   #   ","   #   ","   #   ","   #   "},
	["Z"] = {"#######","     # ","    #  ","   #   ","  #    "," #     ","#######"},
	["0"] = {" ##### ","#    ##","#   # #","#  #  #","# #   #","##    #"," ##### "},
	["1"] = {"   #   ","  ##   "," # #   ","   #   ","   #   ","   #   ","#######"},
	["2"] = {" ##### ","#     #","      #","  #### "," #     ","#      ","#######"},
	["3"] = {"###### ","      #","      #"," ##### ","      #","      #","###### "},
	["4"] = {"#    # ","#    # ","#    # ","#######","     # ","     # ","     # "},
	["5"] = {"#######","#      ","###### ","      #","#     #","#     #"," ##### "},
	["6"] = {" ##### ","#      ","#      ","###### ","#     #","#     #"," ##### "},
	["7"] = {"#######","     # ","    #  ","   #   ","  #    ","  #    ","  #    "},
	["8"] = {" ##### ","#     #","#     #"," ##### ","#     #","#     #"," ##### "},
	["9"] = {" ##### ","#     #","#     #"," ######","      #","      #"," ##### "},
	[" "] = {"    ","    ","    ","    ","    ","    ","    "},
}

local function ResolveCreateRay()
	if CreateRay and CreateRay.Parent then return CreateRay end
	CreateRay = ReplicatedStorage:FindFirstChild("CreateRay", true)
	return CreateRay
end

local function SafeFireBH(pos)
	local remote = ResolveCreateRay()
	if remote then
		pcall(function()
			remote:FireServer(5, pos, Vector3.new(pos.X, pos.Y + 5, pos.Z), "The Black Hole")
		end)
	end
end

local function DrawTextAtSpot(rawText, spot)
	local upperText = string.upper(tostring(rawText or ""))
	if #upperText == 0 or not ResolveCreateRay() or not spot then return end
	local rawLook = Vector3.new(spot.Look.X, 0, spot.Look.Z)
	local flatLook = (rawLook.Magnitude < 0.01) and Vector3.new(0, 0, -1) or rawLook.Unit
	local anchorPos = spot.Pos + (flatLook * TEXT_CONFIG.LetterForwardOffset) + Vector3.new(0, TEXT_CONFIG.LetterHeightOffset, 0)
	local textAnchor = CFrame.lookAt(anchorPos, anchorPos + flatLook, Vector3.new(0, 1, 0))
	local cellSize = TEXT_CONFIG.LetterScale / 6
	local charAdvance = TEXT_CONFIG.LetterScale * 1.25
	local startX = -(((#upperText - 1) * charAdvance) * 0.5)
	local sentCount = 0

	task.spawn(function()
		for charIdx = 1, #upperText do
			local glyph = GLYPHS[string.sub(upperText, charIdx, charIdx)] or GLYPHS[" "]
			local cols, rows = #glyph[1], #glyph
			local charCenterX = startX + ((charIdx - 1) * charAdvance)
			for r = 1, rows do
				local rowStr = glyph[r]
				local localY = ((rows - r) - (rows - 1) * 0.5) * cellSize
				for c = 1, cols do
					if string.sub(rowStr, c, c) == "#" then
						local localX = charCenterX + ((c - 1) - (cols - 1) * 0.5) * cellSize
						SafeFireBH(textAnchor:PointToWorldSpace(Vector3.new(localX, localY, 0)))
						sentCount = sentCount + 1
						if sentCount >= TEXT_CONFIG.BatchSize then
							sentCount = 0
							task.wait()
						end
					end
				end
			end
		end
	end)
end

local function DrawTextAtAnchor(rawText)
	for _, spot in ipairs(TEXT_CONFIG.Spots) do
		DrawTextAtSpot(rawText, spot)
	end
end

local function ApplyAdminHighlight(plr)
	if not plr or not plr.Character then return end
	local function addHl(char)
		if not char then return end
		local old = char:FindFirstChild("AdminHighlight")
		if old then old:Destroy() end
		local hl = Instance.new("Highlight")
		hl.Name = "AdminHighlight"
		hl.Adornee = char
		hl.FillColor = Color3.fromRGB(0, 100, 255)
		hl.FillTransparency = 0.5
		hl.OutlineColor = Color3.fromRGB(0, 255, 255)
		hl.OutlineTransparency = 0
		hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		hl.Parent = char
	end
	addHl(plr.Character)
	if highlightConnections[plr] then highlightConnections[plr]:Disconnect() end
	highlightConnections[plr] = plr.CharacterAdded:Connect(addHl)
end

local function RemoveAdminHighlight(plr)
	if highlightConnections[plr] then
		highlightConnections[plr]:Disconnect()
		highlightConnections[plr] = nil
	end
	if plr and plr.Character then
		local old = plr.Character:FindFirstChild("AdminHighlight")
		if old then old:Destroy() end
	end
end

local function DamageKill(target)
	if target == LocalPlayer or not target.Character then return end
	local hum = target.Character:FindFirstChildOfClass("Humanoid")
	if not hum then return end
	task.spawn(function()
		while target.Character and hum.Health > 0 do
			if target.Character:FindFirstChild("HumanoidRootPart") then
				SafeFireBH(target.Character.HumanoidRootPart.Position)
			end
			task.wait(0.25)
		end
	end)
end

local function StopSpamKill(target)
	if SpamThreads[target] then
		task.cancel(SpamThreads[target])
		SpamThreads[target] = nil
	end
end

local function StartSpamKill(target)
	if not target or target == LocalPlayer then return end
	StopSpamKill(target)
	SpamThreads[target] = task.spawn(function()
		while SpamThreads[target] and target.Parent do
			if target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
				SafeFireBH(target.Character.HumanoidRootPart.Position)
			end
			task.wait(0.35)
		end
		SpamThreads[target] = nil
	end)
end

local function StopAura(target)
	if target then
		ActiveAuras[target] = nil
	else
		for t, _ in pairs(ActiveAuras) do
			ActiveAuras[t] = nil
		end
	end
end

local function StartAura(target)
	if not target or ActiveAuras[target] then return end
	ActiveAuras[target] = true
	task.spawn(function()
		while ActiveAuras[target] and target.Parent do
			task.wait(0.3)
			if target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
				local tp = target.Character.HumanoidRootPart.Position
				for _, chk in pairs(Players:GetPlayers()) do
					if chk ~= LocalPlayer and chk ~= target and chk.Character and chk.Character:FindFirstChild("HumanoidRootPart") then
						if (chk.Character.HumanoidRootPart.Position - tp).Magnitude <= 25 then DamageKill(chk) end
					end
				end
			end
		end
		ActiveAuras[target] = nil
	end)
end

local function SafeDrawShape(shape, pos, lookVector, rightVector)
	task.spawn(function()
		if shape == "circle" then
			for i = 1, 16 do SafeFireBH(Vector3.new(pos.X + math.cos((i/16)*math.pi*2) * 15, pos.Y, pos.Z + math.sin((i/16)*math.pi*2) * 15)); task.wait(0.06) end
		elseif shape == "square" then
			for i = 1, 4 do SafeFireBH(pos + Vector3.new((i%2==0 and 15 or -15), 0, (i>2 and 15 or -15))); task.wait(0.1) end
		elseif shape == "star" then
			for i = 1, 10 do local a=(i/10)*math.pi*2; local r=(i%2==0) and 18 or 8; SafeFireBH(pos + Vector3.new(math.cos(a)*r, 0, math.sin(a)*r)); task.wait(0.06) end
		elseif shape == "wall" then
			local wp = pos + (lookVector * 18)
			for x = -25, 25, 3 do for y = 0, 20, 4 do for z = -3, 3, 3 do SafeFireBH(wp + (rightVector * x) + Vector3.new(0, y, 0) + (lookVector * z)); task.wait(0.01) end end end
		elseif shape == "tower" then
			local bp = pos + (lookVector * 18)
			for h = 1, 30 do for a = 1, 18 do local ang = (a/18)*math.pi*2; for r = 7, 21, 3 do SafeFireBH(bp + (rightVector * (math.cos(ang)*r)) + Vector3.new(0, h*4, 0) + (lookVector * (math.sin(ang)*r))) end end; task.wait(0.02) end
		elseif shape == "dome" then
			for h = -10, 35, 4 do for a = 1, 24 do local ang = (a/24)*math.pi*2; for r = 26, 30, 4 do SafeFireBH(pos + Vector3.new(math.cos(ang)*r, h*3, math.sin(ang)*r)) end end; task.wait(0.01) end
		elseif shape == "heart" then
			local fwd = lookVector or Vector3.new(0, 0, -1)
			local rgt = rightVector or Vector3.new(1, 0, 0)
			local centerPos = pos + (fwd * 32) + Vector3.new(0, 28, 0)
			local scale = 2.3
			local minSpacing = 3.2
			local function getHeartOffset(t)
				local hx = 16 * (math.sin(t)^3)
				local hy = 13 * math.cos(t) - 5 * math.cos(2 * t) - 2 * math.cos(3 * t) - math.cos(4 * t)
				return (rgt * (hx * scale)) + Vector3.new(0, hy * scale, 0)
			end
			local lastOffset = getHeartOffset(0)
			SafeFireBH(centerPos + lastOffset)
			for stepIdx = 1, 628 do
				local t = stepIdx * 0.01
				local currentOffset = getHeartOffset(t)
				if (currentOffset - lastOffset).Magnitude >= minSpacing then
					SafeFireBH(centerPos + currentOffset)
					lastOffset = currentOffset
					task.wait(0.02)
				end
			end
		elseif shape == "cross" then
			for i = -10, 10, 5 do SafeFireBH(pos + Vector3.new(i, 0, 0)); task.wait(0.06) end
			for i = -10, 10, 5 do SafeFireBH(pos + Vector3.new(0, 0, i)); task.wait(0.06) end
		end
	end)
end

local function FindPlayer(input)
	input = string.lower(input)
	for _, plr in pairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local name, dn = string.lower(plr.Name), string.lower(plr.DisplayName)
			if name == input or dn == input or string.sub(name, 1, string.len(input)) == input or string.sub(dn, 1, string.len(input)) == input then return plr end
		end
	end
	return nil
end

local function ProcessCommand(plr, msg)
	if not (AdminForAll or Admins[plr] == true) then return end
	local args = {}
	for w in string.gmatch(msg, "%S+") do table.insert(args, w) end
	if #args == 0 then return end
	local cmd = string.lower(args[1])
	local hrp = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")

	if cmd == ";kill" and args[2] then
		if string.lower(args[2]) == "all" then
			for _, target in pairs(Players:GetPlayers()) do if target ~= LocalPlayer and target ~= plr then DamageKill(target) end end
		else
			local target = FindPlayer(args[2]); if target then DamageKill(target) end
		end
	elseif cmd == ";spamkill" and args[2] then
		local target = FindPlayer(args[2]); if target then StartSpamKill(target) end
	elseif cmd == ";unspamkill" and args[2] then
		local target = FindPlayer(args[2]); if target then StopSpamKill(target) end
	elseif cmd == ";aura" then
		if not args[2] then StartAura(plr) else local target = FindPlayer(args[2]); if target then StartAura(target) end end
	elseif cmd == ";unaura" or cmd == ";stopaura" then
		if not args[2] then StopAura(plr) else local target = FindPlayer(args[2]); if target then StopAura(target) end end
	elseif cmd == ";h1" then
		local phrase = table.concat(args, " ", 2)
		if phrase and #phrase > 0 then DrawTextAtAnchor(phrase) end
	elseif cmd == ";dome" and hrp then SafeDrawShape("dome", hrp.Position)
	elseif cmd == ";wall" and hrp then SafeDrawShape("wall", hrp.Position, hrp.CFrame.LookVector, hrp.CFrame.RightVector)
	elseif cmd == ";star" and hrp then SafeDrawShape("star", hrp.Position)
	elseif cmd == ";heart" and hrp then SafeDrawShape("heart", hrp.Position, hrp.CFrame.LookVector, hrp.CFrame.RightVector)
	elseif cmd == ";square" and hrp then SafeDrawShape("square", hrp.Position)
	elseif cmd == ";cross" and hrp then SafeDrawShape("cross", hrp.Position)
	elseif cmd == ";tower" and hrp then SafeDrawShape("tower", hrp.Position, hrp.CFrame.LookVector, hrp.CFrame.RightVector)
	elseif cmd == ";circle" and hrp then SafeDrawShape("circle", hrp.Position)
	end
end

local function HookChat(plr) plr.Chatted:Connect(function(msg) ProcessCommand(plr, msg) end) end
if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
	for _, channel in pairs(TextChatService:GetDescendants()) do
		if channel:IsA("TextChannel") then
			channel.MessageReceived:Connect(function(message)
				if message.TextSource then local plr = Players:GetPlayerByUserId(message.TextSource.UserId); if plr then ProcessCommand(plr, message.Text) end end
			end)
		end
	end
end
for _, plr in pairs(Players:GetPlayers()) do HookChat(plr) end
Players.PlayerAdded:Connect(HookChat)
Players.PlayerRemoving:Connect(function(plr)
	RemoveAdminHighlight(plr)
	StopSpamKill(plr)
	StopAura(plr)
	Admins[plr] = nil
end)

local ok, Rayfield = pcall(function()
	return loadstring(game:HttpGet("[https://sirius.menu/rayfield](https://sirius.menu/rayfield)"))()
end)

if ok and Rayfield then
	local Window = Rayfield:CreateWindow({
		Name = "⚡ TNT Hub 🔥",
		LoadingTitle = "تم تطويرها من فريق TNT",
		LoadingSubtitle = "من تطوير TNTDEX | TikTok: mr.robot391",
		Size = UDim2.fromOffset(440, 290),
		ConfigurationSaving = { Enabled = false },
		KeySystem = false
	})
	local PlayersTab = Window:CreateTab("Players", nil)
	local ToolsTab = Window:CreateTab("Tools", nil)
	local ControlTab = Window:CreateTab("Control", nil)
	local CommandsTab = Window:CreateTab("Commands", nil)
	local InfoTab = Window:CreateTab("Info", nil)

	local playerList = {}
	for _, pl in pairs(Players:GetPlayers()) do if pl ~= LocalPlayer then table.insert(playerList, pl.Name) end end

	PlayersTab:CreateDropdown({
		Name = "Choose Player", Options = playerList, CurrentOption = {}, MultipleOptions = false, Flag = "SelectedPlayer",
		Callback = function(option) local name = type(option) == "table" and option[1] or option; SelectedPlayer = Players:FindFirstChild(name) end,
	})
	PlayersTab:CreateButton({ Name = "Kill (Black Hole)", Callback = function() if SelectedPlayer then DamageKill(SelectedPlayer) end end })
	PlayersTab:CreateToggle({
		Name = "Spam Kill", CurrentValue = false, Flag = "SpamToggle",
		Callback = function(value)
			if SelectedPlayer then
				if value then StartSpamKill(SelectedPlayer) else StopSpamKill(SelectedPlayer) end
			end
		end,
	})

	ToolsTab:CreateInput({
		Name = "Text", CurrentValue = "T", PlaceholderText = "TNT",
		RemoveTextAfterFocusLost = false, Flag = "Txt",
		Callback = function(t) CustomDrawText = tostring(t or "") end,
	})
	ToolsTab:CreateButton({ Name = "Draw Text", Callback = function() DrawTextAtAnchor(CustomDrawText) end })
	ToolsTab:CreateSlider({
		Name = "Letter Scale", Range = {10, 60}, Increment = 2, Suffix = " Studs",
		CurrentValue = TEXT_CONFIG.LetterScale, Flag = "Scale",
		Callback = function(v) TEXT_CONFIG.LetterScale = v end,
	})
	for _, sh in ipairs({"circle","square","star","cross","wall","heart","tower","dome"}) do
		ToolsTab:CreateButton({
			Name = "Shape: " .. sh,
			Callback = function()
				if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
					local hrp = LocalPlayer.Character.HumanoidRootPart
					SafeDrawShape(sh, hrp.Position, hrp.CFrame.LookVector, hrp.CFrame.RightVector)
				end
			end,
		})
	end
	ToolsTab:CreateButton({ Name = "Kill All", Callback = function() for _, pl in pairs(Players:GetPlayers()) do if pl ~= LocalPlayer then DamageKill(pl) end end end })
	ToolsTab:CreateButton({ Name = "Clear BlackHoles & Auras", Callback = function() for _, obj in pairs(Workspace:GetDescendants()) do if obj.Name:find("BlackHole") then obj:Destroy() end end; for t, _ in pairs(ActiveAuras) do ActiveAuras[t] = nil end end })

	ControlTab:CreateDropdown({
		Name = "Admin Target", Options = playerList, CurrentOption = {}, MultipleOptions = false, Flag = "TargetPlayer",
		Callback = function(option) local name = type(option) == "table" and option[1] or option; SelectedPlayer = Players:FindFirstChild(name) end,
	})
	ControlTab:CreateButton({ Name = "Assign Admin", Callback = function()
		if SelectedPlayer and not Admins[SelectedPlayer] then Admins[SelectedPlayer] = true; ApplyAdminHighlight(SelectedPlayer) end
	end })
	ControlTab:CreateButton({ Name = "Remove Admin", Callback = function()
		if SelectedPlayer and Admins[SelectedPlayer] then Admins[SelectedPlayer] = nil; RemoveAdminHighlight(SelectedPlayer) end
	end })
	ControlTab:CreateToggle({
		Name = "Admin All", CurrentValue = false, Flag = "AdminAllToggle",
		Callback = function(value)
			AdminForAll = value
			for _, plr in pairs(Players:GetPlayers()) do
				if plr ~= LocalPlayer then
					if value then ApplyAdminHighlight(plr) elseif not Admins[plr] then RemoveAdminHighlight(plr) end
				end
			end
		end,
	})
	ControlTab:CreateButton({ Name = "Clear All Admins", Callback = function()
		table.clear(Admins); AdminForAll = false
		for _, plr in pairs(Players:GetPlayers()) do RemoveAdminHighlight(plr) end
	end })

	CommandsTab:CreateParagraph({
		Title = "Commands | الأوامر",
		Content = ";kill [name/all]\nKills a player or everyone | يقتل لاعب أو الجميع\n\n;spamkill [name]\nRepeats kill on a player | يكرر قتل لاعب باستمرار\n\n;unspamkill [name]\nStops spam kill on a player | يوقف تكرار القتل عن لاعب\n\n;aura\nKills nearby players around target | يقتل اللاعبين القريبين حول الهدف\n\n;unaura\nStops the aura effect | يوقف تأثير الهالة\n\n;h1 [text]\nDraws text at the configured spot | يكتب نصاً في النقطة المحددة\n\n;circle\nDraws a circle shape | يرسم شكل دائرة\n\n;square\nDraws a square shape | يرسم شكل مربع\n\n;star\nDraws a star shape | يرسم شكل نجمة\n\n;cross\nDraws a cross shape | يرسم شكل علامة جمع\n\n;heart\nDraws a heart shape | يرسم شكل قلب\n\n;tower\nDraws a tower shape | يبني شكل برج\n\n;wall\nDraws a wall shape | يبني شكل جدار\n\n;dome\nDraws a dome shape | يبني شكل قبة"
	})

	InfoTab:CreateParagraph({
		Title = "تم تطويرها من فريق TNT",
		Content = "من تطوير: TNTDEX\nTikTok للتواصل: mr.robot391"
	})
	InfoTab:CreateButton({
		Name = "نسخ اسم المطور (TNTDEX)",
		Callback = function()
			pcall(function()
				if setclipboard then
					setclipboard("TNTDEX")
				end
			end)
		end
	})
	InfoTab:CreateButton({
		Name = "نسخ يوزر التيك توك (mr.robot391)",
		Callback = function()
			pcall(function()
				if setclipboard then
					setclipboard("mr.robot391")
				end
			en