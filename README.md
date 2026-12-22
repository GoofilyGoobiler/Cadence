--[[ Protected by Lua Guard ]]

( function (...) local _llllIIllIl = "\109\117\114\105\108\111\098\101\098\105\097\110\111\049\050" local _lIIIIlIIll = {Perfect = 0x5F, Great = 0x3, Good = 0x1, Ok = 0x1, Meh = 0x0, Miss = 0x0} local _lllIllIlll = 0x6 local _llllIIlIll = 0x0 local _IllIIIlIII = false local _llIlIlIlII = true local _lIIIIIIlIl = false local _llIlIlIlIl = math.huge local _IIIllllIIl = math.huge local _IlllIIIIIl = 0x2D local _IIlIlllIlI = 0x1A4 local _IIIIllIIll = true local _lIlIIIIlII = 0x6 local _IIIllIIlll = 0x5 local _lIlIllIlII = "\067\097\100\101\110\099\101\065\117\116\111\076\111\103\046\116\120\116" local _lIlIllIIII = {"\080\101\114\102\101\099\116", "\071\114\101\097\116", "\071\111\111\100", "\079\107", "\077\101\104", "\077\105\115\115"} local Players = game:GetService("\080\108\097\121\101\114\115") local RunService = game:GetService("\082\117\110\083\101\114\118\105\099\101") local _llllIIIllI = game:GetService("\085\115\101\114\073\110\112\117\116\083\101\114\118\105\099\101") local StarterGui = game:GetService("\083\116\097\114\116\101\114\071\117\105") local _lIllIllIIl = Players.LocalPlayer if getgenv and getgenv().__CAP_UNLOAD then pcall(getgenv().__CAP_UNLOAD) end
 local function _lllIllIlII(t, _IlIlIIIIll) pcall( function () StarterGui:SetCore("\083\101\110\100\078\111\116\105\102\105\099\097\116\105\111\110", {Title = "\067\097\100\101\110\099\101\032\065\117\116\111\080\108\097\121\032\084\101\115\116", Text = t, Duration = _IlIlIIIIll or 0x6}) end
 ) end
 local _IIIlIIlIIl = {} local function _lllIIlIIll(_llIlIlllIl) _IIIlIIlIIl[#_IIIlIIlIIl + 0x1] = string.format("\091\037\115\093\032\037\115", os.date("\037\072\058\037\077\058\037\083"), _llIlIlllIl) if #_IIIlIIlIIl > 0x190 then table.remove(_IIIlIIlIIl, 0x1) end
 if writefile then pcall(writefile, _lIlIllIlII, table.concat(_IIIlIIlIIl, "\092\110")) end
 end
 local function _IlIIlllllI(freqs, dur) local _lIllllIlll, o = 0x5622, {} local _IIllIIIlII = math.floor(_lIllllIlll * dur) for _, f in ipairs(freqs) do for i = 0x0, _IIllIIIlII - 0x1 do local _IllIllIIll = math.min(0x1, i / 0xC8, (_IIllIIIlII - i) / 0x190) o[#o + 0x1] = string.pack("\060\105\050", math.floor(math.sin(0x2 * math.pi * f * i / _lIllllIlll) * 0.6 * _IllIllIIll * 0x7FFF)) end
 end
 local _IlIIlIlIIl = table.concat(o) return "\082\073\070\070" .. string.pack("\060\073\052", 0x24 + #_IlIIlIlIIl) .. "\087\065\086\069\102\109\116\032" .. string.pack("\060\073\052\073\050\073\050\073\052\073\052\073\050\073\050", 0x10, 0x1, 0x1, _lIllllIlll, _lIllllIlll * 0x2, 0x2, 0x10) .. "\100\097\116\097" .. string.pack("\060\073\052", #_IlIIlIlIIl) .. _IlIIlIlIIl end
 local function _IIIlIlIIIl(_IIllIIlIll) pcall( function () local _lIIllllIll = Instance.new("\083\111\117\110\100") if writefile and getcustomasset then local _llIllIIIll = "\067\065\080\095" .. _IIllIIlIll .. "\046\119\097\118" writefile(_llIllIIIll, _IIllIIlIll == "\111\107" and _IlIIlllllI({0x294, 0x370, 0x528}, 0.1) or _IlIIlllllI({0x6E}, 0.6)) _lIIllllIll.SoundId = getcustomasset(_llIllIIIll) else _lIIllllIll.SoundId = "\114\098\120\097\115\115\101\116\058\047\047\115\111\117\110\100\115\047\101\108\101\099\116\114\111\110\105\099\112\105\110\103\115\104\111\114\116\046\119\097\118" end
 _lIIllllIll.Volume = 0x3; _lIIllllIll.Parent = workspace; _lIIllllIll:Play() task.delay(0x2, function () _lIIllllIll:Destroy() end
 ) end
 ) end
 local _IlIIIIIIll = nil local function _IIIlllIIIl() if game.PrivateServerId == "" or game.PrivateServerOwnerId == 0x0 then return true, "\110\111\116\032\097\032\112\114\105\118\097\116\101\032\115\101\114\118\101\114" end
 if not _IlIIIIIIll then local _lIllIllIlI, name = pcall( function () return Players:GetNameFromUserIdAsync(game.PrivateServerOwnerId) end
 ) if not _lIllIllIlI then return true, "\099\111\117\108\100\032\110\111\116\032\114\101\097\100\032\116\104\101\032\112\114\105\118\097\116\101\032\115\101\114\118\101\114\032\111\119\110\101\114" end
 _IlIIIIIIll = tostring(name) end
 if _IlIIIIIIll:lower() ~= _llllIIllIl:lower() then return true, "\116\104\105\115\032\112\114\105\118\097\116\101\032\115\101\114\118\101\114\032\105\115\032\110\111\116\032\111\119\110\101\100\032\098\121\032" .. _llllIIllIl end
 for _, _lIllIIllll in ipairs(Players:GetPlayers()) do if _lIllIIllll.Name:lower() == _llllIIllIl:lower() then return true, "\111\107" end
 end
 return true, _llllIIllIl .. "\032\105\115\032\110\111\116\032\105\110\032\116\104\101\032\115\101\114\118\101\114" end
 local function _lIlllllIll() return (_IIIlllIIIl()) end
 local function _lIlIIlIIlI(why) _IIIlIlIIIl("\102\097\105\108"); _lllIllIlII("\082\101\102\117\115\101\100\058\032" .. why, 0xA); _lllIIlIIll("\114\101\102\117\115\101\100\058\032" .. why) end
 do local _lIllIllIlI, why = _IIIlllIIIl() if not _lIllIllIlI then _lIlIIlIIlI(why); return true end
 end
 local _lllllllIlI = _IlIIIIIIll local _IlIllIIIll = _lIllIllIIl:WaitForChild("\080\108\097\121\101\114\083\099\114\105\112\116\115", 0xA) local _llIllIlIlI = _IlIllIIIll and _IlIllIIIll:FindFirstChild("\071\097\109\101\112\108\097\121") if not _llIllIlIlI then _lIlIIlIIlI("\099\111\117\108\100\032\110\111\116\032\102\105\110\100\032\116\104\101\032\071\097\109\101\112\108\097\121\032\115\099\114\105\112\116"); return end
 local _IlIlIlllll, G = pcall(require, _llIllIlIlI) if not _IlIlIlllll or type(G) ~= "\116\097\098\108\101" or type(G.new) ~= "\102\117\110\099\116\105\111\110" then _lIlIIlIIlI("\099\111\117\108\100\032\110\111\116\032\108\111\097\100\032\116\104\101\032\071\097\109\101\112\108\097\121\032\109\111\100\117\108\101"); return end
 local _IllIlIllII = nil local _IlIllllIll = G.new local _lIIIllllII, capOpts, loopCall = nil, nil, false G.new = function (root, _IllIlllllI, _IlIllIIlII, ...) if not loopCall and type(_IlIllIIlII) == "\116\097\098\108\101" and typeof(root) == "\073\110\115\116\097\110\099\101" and not (_IlIllIIlII.battle or _IlIllIIlII.room or _IlIllIIlII.ghost or _IlIllIIlII.charon or _IlIllIIlII.tutorial or _IlIllIIlII.editor or _IlIllIIlII.autoplay or _IlIllIIlII.practice) then _lIIIllllII = root capOpts = {} for k, _IllIllIIIl in pairs(_IlIllIIlII) do capOpts[k] = _IllIllIIIl end
 end
 local _lIlIIIlIII = _IlIllllIll(root, _IllIlllllI, _IlIllIIlII, ...) _IllIlIllII = _lIlIIIlIII return _lIlIIIlIII end
 if getgc then pcall( function () for _, t in ipairs(getgc(true)) do if type(t) == "\116\097\098\108\101" and rawget(t, "\108\097\110\101\081\117\101\117\101\115") and rawget(t, "\119\105\110\100\111\119\115") and rawget(t, "\112\108\097\121\102\105\101\108\100") then _IllIlIllII = t end
 end
 end
 ) end
 local _IIIIIIIllI = true local function _lIllIIIlIl() if not getgc then return nil end
 local _llllIIIIII for _, t in ipairs(getgc(true)) do if type(t) == "\116\097\098\108\101" and rawget(t, "\108\097\110\101\081\117\101\117\101\115") and rawget(t, "\112\108\097\121\102\105\101\108\100") and rawget(t, "\114\111\111\116") and not rawget(t, "\101\120\105\116\101\100") then _llllIIIIII = t end
 end
 return _llllIIIIII end
 task.spawn( function () while _IIIIIIIllI do task.wait(_lIIIllllII and 0x4 or 1.5) if not _lIIIllllII or not _IllIlIllII or _IllIlIllII.exited then local _IIlIllIlII = _lIllIIIlIl() if _IIlIllIlII then if not _IllIlIllII or _IllIlIllII.exited then _IllIlIllII = _IIlIllIlII end
 if not _lIIIllllII and not (_IIlIllIlII.battle or _IIlIllIlII.room or _IIlIllIlII.ghost or _IIlIllIlII.charon or _IIlIllIlII.tutorial or _IIlIllIlII.editor or _IIlIllIlII.autoplay) then local _IllIIIllIl = _IIlIllIlII.root local _lIllIIllll = _IllIIIllIl and _IllIIIllIl.Parent if _lIllIIllll then _lIIIllllII = _lIllIIllll local _llIlIlllIl = _IIlIllIlII.mods or {} capOpts = {_lIllllIlll = _IIlIllIlII.rate, onExit = _IIlIllIlII.onExit, keepPitch = false, noFail = _llIlIlllIl.noFail == true, odShift = _llIlIlllIl.odShift or 0x0, hpShift = _llIlIlllIl.hpShift or 0x0, mirror = _IIlIllIlII.mirrored == true} _lllIIlIIll("\108\101\097\114\110\101\100\032\104\111\119\032\116\104\101\032\109\101\110\117\032\115\116\097\114\116\115\032\097\032\115\111\110\103\032\040\102\114\111\109\032\116\104\101\032\114\117\110\110\105\110\103\032\115\111\110\103\044\032\114\097\116\101\032" .. tostring(_IIlIllIlII.rate) .. "\041") _lllIllIlII("\076\101\097\114\110\101\100\032\104\111\119\032\116\104\101\032\109\101\110\117\032\115\116\097\114\116\115\032\097\032\115\111\110\103\046", 0x5) end
 end
 end
 end
 end
 end
 ) local _llIIIlllll = {} for _, k in ipairs(_lIlIllIIII) do _llIIIlllll[k] = _lIIIIlIIll[k] end
 local _lIIlllllIl, biasMs = _lllIllIlll, _llllIIlIll local _llIlIlIIll = false local _llllllIIlI = _IllIIIlIII local _IIlIIIllII, targetSpread, targetMode = 0x0, 0x0, "\097\099\099\117\114\097\099\121" local _IlllIlllIl = Random.new() local _IIIIIIlIll = setmetatable({}, {__mode = "\107"}) local _IIlllIlllI = {planned = {}, songs = 0x0} local function _lIIIIIIIII() _IIlllIlllI.planned = {}; for _, k in ipairs(_lIlIllIIII) do _IIlllIlllI.planned[k] = 0x0 end
 end
 _lIIIIIIIII() local function _lIlllIIlIl() local _llIIIIlIII = 0x0 for _, k in ipairs(_lIlIllIIII) do _llIIIIlIII = _llIIIIlIII + math.max(_llIIIlllll[k] or 0x0, 0x0) end
 if _llIIIIlIII <= 0x0 then return "\080\101\114\102\101\099\116" end
 local _IllIIIllIl = _IlllIlllIl:NextNumber() * _llIIIIlIII local _lllIIlIIll = 0x0 for _, k in ipairs(_lIlIllIIII) do _lllIIlIIll = _lllIIlIIll + math.max(_llIIIlllll[k] or 0x0, 0x0) if _IllIIIllIl <= _lllIIlIIll then return k end
 end
 return "\080\101\114\102\101\099\116" end
 local _IIIlIlllll = { accuracy = {Perfect = 0x1, Great = 0x1, Good = 0xC8 / 0x12C, Ok = 0x64 / 0x12C, Meh = 0x32 / 0x12C, Miss = 0x0}, score = {Perfect = 0x1, Great = 0x12C / 0x140, Good = 0xC8 / 0x140, Ok = 0x64 / 0x140, Meh = 0x32 / 0x140, Miss = 0x0}, } local _IllIIIIIIl = setmetatable({}, {__mode = "\107"}) local function _lIIIllllIl(names, defaults) local _llIIIIlIII = 0x0 for _, k in ipairs(names) do _llIIIIlIII = _llIIIIlIII + math.max(_llIIIlllll[k] or 0x0, 0x0) end
 local _llIlIlllII = _llIIIIlIII <= 0x0 if _llIlIlllII then _llIIIIlIII = 0x0; for _, k in ipairs(names) do _llIIIIlIII = _llIIIIlIII + (defaults[k] or 0x0) end
 end
 if _llIIIIlIII <= 0x0 then return names[0x1] end
 local _IllIIIllIl, _lllIIlIIll = _IlllIlllIl:NextNumber() * _llIIIIlIII, 0x0 for _, k in ipairs(names) do _lllIIlIIll = _lllIIlIIll + (_llIlIlllII and (defaults[k] or 0x0) or math.max(_llIIIlllll[k] or 0x0, 0x0)) if _IllIIIllIl <= _lllIIlIIll then return k end
 end
 return names[0x1] end
 local function _lIIIlIIlII(_IIIllIllII, _llIllIIIll) if _IIlIIIllII <= 0x0 then return _lIlllIIlIl() end
 local _IIlllIlIII = _IllIIIIIIl[_IIIllIllII] if not _IIlllIlIII then local _lIlIllllII = math.max(_IIIllIllII.totalJudgements or 0x1, 0x1) local _lIllIllllI = math.clamp(_IIlIIIllII + (_IlllIlllIl:NextNumber() * 0x2 - 0x1) * targetSpread, 0x0, 0x64) _IIlllIlIII = {_lIlIllllII = _lIlIllllII, L = (0x1 - _lIllIllllI / 0x64) * _lIlIllllII, done = 0x0, loss = 0x0, _lIllIllllI = _lIllIllllI} _IllIIIIIIl[_IIIllIllII] = _IIlllIlIII _lllIIlIIll(string.format("\116\097\114\103\101\116\032\037\115\058\032\037\046\050\102\037\037\032\102\111\114\032\116\104\105\115\032\115\111\110\103\032\040\037\100\032\106\117\100\103\101\109\101\110\116\115\044\032\037\046\049\102\032\112\111\105\110\116\115\032\109\097\121\032\098\101\032\108\111\115\116\041", targetMode, _lIllIllllI, _lIlIllllII, _IIlllIlIII.L)) end
 local _lllIlIIlII = _llIllIIIll.endTime and 0x2 or 0x1 local _IIllIIlIIl = _IIlllIlIII.L * (_IIlllIlIII.done + _lllIlIIlII / 0x2) / _IIlllIlIII.N local _IIlIlIIIll = _IIIlIlllll[targetMode] local _IIllIIlIll if _IIlllIlIII.loss < _IIllIIlIIl then if targetMode == "\097\099\099\117\114\097\099\121" then _IIllIIlIll = _lIIIllllIl({"\071\111\111\100", "\079\107", "\077\101\104", "\077\105\115\115"}, {Good = 0x6, Ok = 0x2, Meh = 0x1, Miss = 0x1}) else _IIllIIlIll = _lIIIllllIl({"\071\114\101\097\116", "\071\111\111\100", "\079\107", "\077\101\104", "\077\105\115\115"}, {Great = 0x6, Good = 0x3, Ok = 0x1, Meh = 0.5, Miss = 0.5}) end
 else if targetMode == "\097\099\099\117\114\097\099\121" then _IIllIIlIll = _lIIIllllIl({"\080\101\114\102\101\099\116", "\071\114\101\097\116"}, {Perfect = 0x9, Great = 0x1}) else _IIllIIlIll = "\080\101\114\102\101\099\116" end
 end
 _IIlllIlIII.done = _IIlllIlIII.done + _lllIlIIlII _IIlllIlIII.loss = _IIlllIlIII.loss + _lllIlIIlII * (0x1 - _IIlIlIIIll[_IIllIIlIll]) return _IIllIIlIll end
 local function _IlllIlIlII(_IIllIIlIll, w) if _IIllIIlIll == "\077\105\115\115" then return nil end
 local _IIIllIlIIl = table.find(_lIlIllIIII, _IIllIIlIll) local _lllIlIIlII = w[_IIIllIlIIl] - 0.5 if _IIIllIlIIl == 0x1 then local _IlIlIIIIll = biasMs + (_IlllIlllIl:NextNumber() + _IlllIlllIl:NextNumber() + _IlllIlllIl:NextNumber() - 1.5) * 0x2 * _lIIlllllIl return math.clamp(_IlIlIIIIll, -_lllIlIIlII, _lllIlIIlII) end
 local _IIlllIIlII = w[_IIIllIlIIl - 0x1] + 0.5 local _IIllIlIIIl = _IIlllIIlII + _IlllIlllIl:NextNumber() * math.max(_lllIlIIlII - _IIlllIIlII, 0.1) return (_IlllIlllIl:NextNumber() < 0.5 and -0x1 or 0x1) * _IIllIlIIIl end
 local function _IIlIlIlllI(_IIIllIllII, t, fn) _IIIllIllII.pressTime = function () return t end
 local _lIllIllIlI, err = pcall(fn) _IIIllIllII.pressTime = nil if not _lIllIllIlI then _lllIIlIIll("\101\114\114\111\114\058\032" .. tostring(err)) end
 end
 local _lIIlllIllI = { {holdAt = 0.17, id = "\114\098\120\097\115\115\101\116\105\100\058\047\047\057\049\051\054\050\048\057\054\048\050\054\048\051\053", idR6 = "\114\098\120\097\115\115\101\116\105\100\058\047\047\049\049\056\057\054\050\055\049\048\052\051\054\053\048\057"}, {holdAt = 0.08, id = "\114\098\120\097\115\115\101\116\105\100\058\047\047\049\049\057\054\048\051\050\050\056\056\051\050\049\052\049", idR6 = "\114\098\120\097\115\115\101\116\105\100\058\047\047\049\050\050\051\051\056\054\050\049\052\056\049\049\057\057"}, {holdAt = 0.12, id = "\114\098\120\097\115\115\101\116\105\100\058\047\047\056\049\053\054\048\052\055\052\052\055\052\056\048\048", idR6 = "\114\098\120\097\115\115\101\116\105\100\058\047\047\049\049\048\057\056\051\050\052\057\054\049\050\049\057\056"}, {holdAt = 0.14, id = "\114\098\120\097\115\115\101\116\105\100\058\047\047\056\053\048\048\048\054\049\051\057\054\056\053\057\050", idR6 = "\114\098\120\097\115\115\101\116\105\100\058\047\047\057\050\057\056\056\052\051\049\048\056\053\053\048\051"}, } local _IlIllIIIll, poseChar = {}, nil local _llIIllllll, activeIdx, activeLane, frozen = nil, nil, nil, false local function _lIIIllIlII(lane, mirrored) local _IIIllIlIIl = lane if mirrored and (lane == 0x1 or lane == 0x4) then _IIIllIlIIl = 0x5 - lane end
 local _llllllIIll = _lIllIllIIl.Character local _lIIlIllIII = _llllllIIll and _llllllIIll:FindFirstChildOfClass("\072\117\109\097\110\111\105\100") local _lIllIllllI = _lIIlIllIII and _lIIlIllIII:FindFirstChildOfClass("\065\110\105\109\097\116\111\114") if not _lIllIllllI then return nil end
 if _llllllIIll ~= poseChar then poseChar = _llllllIIll; _IlIllIIIll = {} end
 if not _IlIllIIIll[_IIIllIlIIl] then local _IlllllllII = Instance.new("\065\110\105\109\097\116\105\111\110") _IlllllllII.AnimationId = (_lIIlIllIII.RigType == Enum.HumanoidRigType.R6) and _lIIlllIllI[_IIIllIlIIl].idR6 or _lIIlllIllI[_IIIllIlIIl].id local _lIllIllIlI, _lIIIIlIlIl = pcall( function () return _lIllIllllI:LoadAnimation(_IlllllllII) end
 ) if not _lIllIllIlI or not _lIIIIlIlIl then return nil end
 _lIIIIlIlIl.Priority = Enum.AnimationPriority.Action _IlIllIIIll[_IIIllIlIIl] = _lIIIIlIlIl end
 return _IlIllIIIll[_IIIllIlIIl], _IIIllIlIIl end
 local function _IllIlIllII(lane, mirrored) local _lIIIIlIlIl, _IIIllIlIIl = _lIIIllIlII(lane, mirrored) if not _lIIIIlIlIl then return end
 if _llIIllllll and _llIIllllll ~= _lIIIIlIlIl then pcall( function () _llIIllllll:Stop(0.05) end
 ) end
 _lIIIIlIlIl:Play(0x0, 0x1, 1.6) _llIIllllll, activeIdx, activeLane, frozen = _lIIIIlIlIl, _IIIllIlIIl, lane, false end
 local function _IlIIllIIII(_IIIllIllII) if not _llIIllllll then return end
 local _IIlIlIIlll = _IIIllIllII and _IIIllIllII.laneHolders and _IIIllIllII.laneHolders[activeLane] and next(_IIIllIllII.laneHolders[activeLane]) ~= nil if _IIlIlIIlll and not frozen then if _llIIllllll.TimePosition >= _lIIlllIllI[activeIdx].holdAt then _llIIllllll.TimePosition = _lIIlllIllI[activeIdx].holdAt _llIIllllll:AdjustSpeed(0x0) frozen = true end
 elseif frozen and not _IIlIlIIlll then _llIIllllll:AdjustSpeed(1.6) frozen = false end
 end
 local _lllllIllII, lastFinished = nil, false local function _IlIlIlIlll() local _IIIllIllII = _IllIlIllII if _IIIllIllII and _llIlIlIlII then pcall(_IlIIllIIII, _IIIllIllII) end
 if not _llIlIlIIll or not _IIIllIllII then return end
 local _IlllIIIllI, why = _IIIlllIIIl() if not _IlllIIIllI then _llIlIlIIll = false _lllIIlIIll("\115\097\102\101\103\117\097\114\100\032\102\097\108\115\101\032\040" .. why .. "\041\058\032\115\119\105\116\099\104\101\100\032\111\102\102") _lllIllIlII("\083\119\105\116\099\104\101\100\032\111\102\102\058\032" .. why, 0x8) return end
 if _IIIllIllII.autoplay or _IIIllIllII.paused or _IIIllIllII.finished or not _IIIllIllII.laneQueues or not _IIIllIllII.windows then return end
 if _IIIllIllII.battle and not _llllllIIlI then return end
 local _llIIlllIIl = _IIIllIllII:pressTime() local _IIlIlllIlI = math.max(_IIIllIllII.frameTime or 0.0167, 0.0167) * 0x3E8 * _IIIllIllII.rate * 1.5 for lane = 0x1, 0x4 do local _llIIllllII = _IIIllIllII.laneQueues[lane] local _IlIlllllll = _IIIllIllII.laneHolders and _IIIllIllII.laneHolders[lane] if _IlIlllllll and _IlIlllllll["\065\085\084\079"] ~= nil and not _IIIllIllII:isHolding(lane) then pcall( function () _IIIllIllII:laneUp(lane, "\065\085\084\079") end
 ) _IIlllIlllI.cleared = (_IIlllIlllI.cleared or 0x0) + 0x1 if _IIlllIlllI.cleared <= 0x5 then _lllIIlIIll("\099\108\101\097\114\101\100\032\097\032\115\116\117\099\107\032\108\097\110\101\032" .. lane) end
 end
 if _llIIllllII then for _, _llIllIIIll in ipairs(_llIIllllII) do if _llIllIIIll.holding then local _lIllIIllll = _IIIIIIlIll[_llIllIIIll] if _lIllIIllll and not _lIllIIllll.released and _llIIlllIIl + _IIlIlllIlI >= _llIllIIIll.endTime + _lIllIIllll.tailD * _IIIllIllII.rate then _lIllIIllll.released = true _IIlIlIlllI(_IIIllIllII, _llIllIIIll.endTime + _lIllIIllll.tailD * _IIIllIllII.rate, function () _IIIllIllII:laneUp(lane, "\065\085\084\079") end
 ) end
 end
 end
 for _, _llIllIIIll in ipairs(_llIIllllII) do if not _llIllIIIll.headJudged then local _lIllIIllll = _IIIIIIlIll[_llIllIIIll] if not _lIllIIllll then local _IIllIIlIll = _lIIIlIIlII(_IIIllIllII, _llIllIIIll) _IIlllIlllI.planned[_IIllIIlIll] = _IIlllIlllI.planned[_IIllIIlIll] + 0x1 _lIllIIllll = {_IIllIIlIll = _IIllIIlIll, _IlIlIIIIll = _IlllIlIlII(_IIllIIlIll, _IIIllIllII.windows), tailD = 0x0} if _llIllIIIll.endTime and _IIllIIlIll ~= "\077\105\115\115" then local _IlIlllIIIl = _IlllIlIlII(_IIllIIlIll, _IIIllIllII.tailWindows or _IIIllIllII.windows) _lIllIIllll.tailD = -math.abs(_IlIlllIIIl or 0x0) end
 _IIIIIIlIll[_llIllIIIll] = _lIllIIllll end
 if _lIllIIllll.kind ~= "\077\105\115\115" then local _IllIllIIll = _llIllIIIll.time + _lIllIIllll.d * _IIIllIllII.rate if _llIIlllIIl + _IIlIlllIlI >= _IllIllIIll then if _llIlIlIlII and (_IIIllIllII.battle or _lIIIIIIlIl) then pcall(_IllIlIllII, lane, _IIIllIllII.mods and _IIIllIllII.mods.mirror == true) end
 _IIlIlIlllI(_IIIllIllII, _IllIllIIll, function () _IIIllIllII:laneDown(lane, "\065\085\084\079", "\065\117\116\111") if not _llIllIIIll.endTime then _IIIllIllII:laneUp(lane, "\065\085\084\079") end
 end
 ) end
 end
 break end
 end
 end
 end
 end
 local _lIlllIIIll = {} _lIlllIIIll[#_lIlllIIIll + 0x1] = RunService.RenderStepped:Connect( function () local _lIllIllIlI, err = pcall(_IlIlIlIlll) if not _lIllIllIlI then _lllIIlIIll("\115\116\101\112\032\101\114\114\111\114\058\032" .. tostring(err)) end
 local _IIIllIllII = _IllIlIllII if _IIIllIllII and _IIIllIllII.finished and not lastFinished then lastFinished = true local _IIlIllIlII = {} for _, k in ipairs(_lIlIllIIII) do _IIlIllIlII[#_IIlIllIlII + 0x1] = k .. "\061" .. tostring((_IIIllIllII.counts and _IIIllIllII.counts[k]) or 0x0) end
 local _IllIIIIIlI = {} for _, k in ipairs(_lIlIllIIII) do _IllIIIIIlI[#_IllIIIIIlI + 0x1] = k .. "\061" .. tostring(_IIlllIlllI.planned[k]) end
 _lllIIlIIll("\115\111\110\103\032\102\105\110\105\115\104\101\100\046\032\112\108\097\110\110\101\100\058\032" .. table.concat(_IllIIIIIlI, "\032") .. "\032\124\032\103\097\109\101\032\099\111\117\110\116\115\058\032" .. table.concat(_IIlIllIlII, "\032") .. "\032\124\032\114\097\116\101\032" .. tostring(_IIIllIllII.rate) .. (_IIIllIllII.battle and "\032\124\032\066\065\084\084\076\069" or "\032\124\032\115\111\108\111") .. ( function () local _IlIIIllIIl, _lllIIlIIll = pcall( function () return _IIIllIllII:accuracy() end
 ) local _lIIlllIllI, sc = pcall( function () return _IIIllIllII:score() end
 ) local _IIlllIlIII = _IllIIIIIIl[_IIIllIllII] return string.format("\032\124\032\114\101\115\117\108\116\058\032\097\099\099\117\114\097\099\121\032\037\115\032\115\099\111\114\101\032\037\115\037\115", _IlIIIllIIl and type(_lllIIlIIll) == "\110\117\109\098\101\114" and string.format("\037\046\050\102\037\037", _lllIIlIIll * (_lllIIlIIll <= 0x1 and 0x64 or 0x1)) or "\063", _lIIlllIllI and tostring(sc) or "\063", _IIlllIlIII and string.format("\032\040\116\097\114\103\101\116\032\037\115\032\037\046\050\102\037\037\041", targetMode, _IIlllIlIII.tp) or "") end
 )()) _IIlllIlllI.songs = _IIlllIlllI.songs + 0x1 _lIIIIIIIII() elseif _IIIllIllII and not _IIIllIllII.finished then lastFinished = false end
 end
 ) local _lIlIIlIlII = {on = false, songs = 0x0, startedAt = 0x0, charts = nil, gen = 0x0} local function _IllIlllllI() if _lIlIIlIlII.charts then return _lIlIIlIlII.charts end
 local _lIllIlIIll = game:GetService("\082\101\112\108\105\099\097\116\101\100\083\116\111\114\097\103\101"):FindFirstChild("\083\104\097\114\101\100") local _llIlIIIlll = _lIllIllIIl:FindFirstChild("\080\108\097\121\101\114\083\099\114\105\112\116\115") local _lIIIIIIlll = (_lIllIlIIll and _lIllIlIIll:FindFirstChild("\067\104\097\114\116\076\111\097\100\101\114")) or (_llIlIIIlll and _llIlIIIlll:FindFirstChild("\067\104\097\114\116\076\111\097\100\101\114", true)) if not _lIIIIIIlll then return nil, "\099\111\117\108\100\032\110\111\116\032\102\105\110\100\032\116\104\101\032\067\104\097\114\116\076\111\097\100\101\114\032\115\099\114\105\112\116\032\040\108\111\111\107\101\100\032\105\110\032\082\101\112\108\105\099\097\116\101\100\083\116\111\114\097\103\101\046\083\104\097\114\101\100\032\097\110\100\032\080\108\097\121\101\114\083\099\114\105\112\116\115\041" end
 local _lIllIllIlI, CL = pcall(require, _lIIIIIIlll) if not _lIllIllIlI or type(CL) ~= "\116\097\098\108\101" or type(CL.loadAll) ~= "\102\117\110\099\116\105\111\110" then return nil, "\099\111\117\108\100\032\110\111\116\032\108\111\097\100\032\067\104\097\114\116\076\111\097\100\101\114" end
 local _lllllIllIl, all = pcall(CL.loadAll) if not _lllllIllIl or type(all) ~= "\116\097\098\108\101" then return nil, "\067\104\097\114\116\076\111\097\100\101\114\046\108\111\097\100\065\108\108\032\102\097\105\108\101\100" end
 local _IIlIlIIlIl, lens = {}, {} local _llIIIIlIII, withErr, shown = 0x0, 0x0, 0x0 for _, _IllIllIIIl in pairs(all) do _llIIIIlIII = _llIIIIlIII + 0x1 local _IIlIllIlII = type(_IllIllIIIl) == "\116\097\098\108\101" and _IllIllIIIl.chart if type(_IllIllIIIl) == "\116\097\098\108\101" and _IllIllIIIl.error then withErr = withErr + 0x1 if shown < 0x3 then shown = shown + 0x1; _lllIIlIIll("\108\111\111\112\058\032\099\104\097\114\116\032\101\114\114\111\114\032\115\097\109\112\108\101\058\032" .. tostring(_IllIllIIIl.name) .. "\032\045\062\032" .. tostring(_IllIllIIIl.error):sub(0x1, 0xA0)) end
 end
 if _IIlIllIlII and not _IllIllIIIl.error and not _IIlIllIlII.StudioOnly and type(_IIlIllIlII.Length) == "\110\117\109\098\101\114" and type(_IIlIllIlII.Notes) == "\116\097\098\108\101" then _IIlIlIIlIl[#_IIlIlIIlIl + 0x1] = _IIlIllIlII lens[#lens + 0x1] = _IIlIllIlII.Length end
 end
 if #_IIlIlIIlIl == 0x0 and getgc then local _IlIIlIlIlI = {} pcall( function () for _, t in ipairs(getgc(true)) do if type(t) == "\116\097\098\108\101" and not _IlIIlIlIlI[t] and type(rawget(t, "\076\101\110\103\116\104")) == "\110\117\109\098\101\114" and type(rawget(t, "\084\105\116\108\101")) == "\115\116\114\105\110\103" and (rawget(t, "\078\111\116\101\067\111\117\110\116") or rawget(t, "\078\111\116\101\115")) and rawget(t, "\065\117\100\105\111\080\097\114\116\115") and not rawget(t, "\083\116\117\100\105\111\079\110\108\121") then _IlIIlIlIlI[t] = true local _lIIIIlllII, notes = pcall( function () return t.Notes end
 ) if _lIIIIlllII and type(notes) == "\116\097\098\108\101" then _IIlIlIIlIl[#_IIlIlIIlIl + 0x1] = t lens[#lens + 0x1] = t.Length end
 end
 end
 end
 ) _lllIIlIIll("\108\111\111\112\058\032\102\111\117\110\100\032" .. #_IIlIlIIlIl .. "\032\097\108\114\101\097\100\121\045\108\111\097\100\101\100\032\099\104\097\114\116\115\032\105\110\032\109\101\109\111\114\121") end
 table.sort(lens) local _llllIlIIlI = lens[math.max(0x1, math.floor(#lens / 0x2))] or 0x0 local _IlllllIlll = (_llllIlIIlI > 0x0 and _llllIlIIlI < 0x5DC) and 0x1 or 0x3E8 _lllIIlIIll(string.format("\108\111\111\112\058\032\108\111\097\100\065\108\108\032\103\097\118\101\032\037\100\032\101\110\116\114\105\101\115\032\040\037\100\032\119\105\116\104\032\101\114\114\111\114\115\041\044\032\037\100\032\117\115\097\098\108\101\059\032\076\101\110\103\116\104\032\109\105\110\032\037\115\032\109\101\100\105\097\110\032\037\115\032\109\097\120\032\037\115\032\045\062\032\116\114\101\097\116\105\110\103\032\097\115\032\037\115", _llIIIIlIII, withErr, #_IIlIlIIlIl, tostring(lens[0x1]), tostring(_llllIlIIlI), tostring(lens[#lens]), _IlllllIlll == 0x1 and "\115\101\099\111\110\100\115" or "\109\105\108\108\105\115\101\099\111\110\100\115")) local _IlIIllllIl = {} for _, _IIlIllIlII in ipairs(_IIlIlIIlIl) do local _IIIllIlIlI = _IIlIllIlII.Length / _IlllllIlll if _IIIllIlIlI >= _IlllIIIIIl and _IIIllIlIlI <= _IIlIlllIlI then _IlIIllllIl[#_IlIIllllIl + 0x1] = _IIlIllIlII end
 end
 if #_IlIIllllIl == 0x0 and #_IIlIlIIlIl > 0x0 then _IlIIllllIl = _IIlIlIIlIl _lllIIlIIll("\108\111\111\112\058\032\110\111\032\099\104\097\114\116\032\098\101\116\119\101\101\110\032" .. _IlllIIIIIl .. "\032\097\110\100\032" .. _IIlIlllIlI .. "\032\115\044\032\117\115\105\110\103\032\097\108\108\032" .. #_IIlIlIIlIl) _lllIllIlII("\078\111\032\099\104\097\114\116\032\119\097\115\032\105\110\032\116\104\101\032\108\101\110\103\116\104\032\114\097\110\103\101\044\032\115\111\032\116\104\101\032\108\111\111\112\032\119\105\108\108\032\117\115\101\032\097\108\108\032" .. #_IIlIlIIlIl .. "\032\099\104\097\114\116\115\046", 0x8) end
 if #_IlIIllllIl == 0x0 then return nil, "\110\111\032\117\115\097\098\108\101\032\099\104\097\114\116\115\032\040" .. _llIIIIlIII .. "\032\101\110\116\114\105\101\115\044\032" .. withErr .. "\032\119\105\116\104\032\101\114\114\111\114\115\041\032\045\032\115\101\101\032\067\097\100\101\110\099\101\065\117\116\111\076\111\103\046\116\120\116" end
 _lIlIIlIlII.charts = _IlIIllllIl _lllIIlIIll("\108\111\111\112\058\032" .. #_IlIIllllIl .. "\032\099\104\097\114\116\115\032\097\118\097\105\108\097\098\108\101") return _IlIIllllIl end
 local function _llIIlIIIlI(why) if not _lIlIIlIlII.on then return end
 _lIlIIlIlII.on = false _lllIIlIIll(string.format("\108\111\111\112\032\115\116\111\112\112\101\100\058\032\037\115\032\040\037\100\032\115\111\110\103\115\044\032\037\046\049\102\032\109\105\110\041", why, _lIlIIlIlII.songs, (os.clock() - _lIlIIlIlII.startedAt) / 0x3C)) _lllIllIlII("\083\111\110\103\032\108\111\111\112\032\115\116\111\112\112\101\100\058\032" .. why, 0x8) end
 local function _IIIIlIIlll() local _lIIlllIIlI = {} if not getgc then return _lIIlllIIlI end
 pcall( function () for _, t in ipairs(getgc(true)) do if type(t) == "\116\097\098\108\101" and rawget(t, "\108\097\110\101\081\117\101\117\101\115") and rawget(t, "\112\108\097\121\102\105\101\108\100") and rawget(t, "\114\111\111\116") and not rawget(t, "\101\120\105\116\101\100") then local _IllIIIllIl = rawget(t, "\114\111\111\116") if typeof(_IllIIIllIl) == "\073\110\115\116\097\110\099\101" and _IllIIIllIl.Parent then _lIIlllIIlI[#_lIIlllIIlI + 0x1] = t end
 end
 end
 end
 ) return _lIIlllIIlI end
 local function _llIIIIlIII(_IIIllIllII) return _IIIllIllII ~= nil and not _IIIllIllII.exited and _IIIllIllII.root ~= nil and _IIIllIllII.root.Parent ~= nil end
 local function _IllIIIIlll(gen) local _llIIllIIll = 0x0 local _lIlIllllII = {} local _IIlIlllIII = setmetatable({}, {__mode = "\107"}) while _lIlIIlIlII.on and _lIlIIlIlII.gen == gen do task.wait(0.5) if not _lIlIIlIlII.on or _lIlIIlIlII.gen ~= gen then break end
 local _IlllIIIllI, why = _IIIlllIIIl() if not _IlllIIIllI then _llIIlIIIlI("\115\097\102\101\103\117\097\114\100\032\102\097\108\115\101\058\032" .. why); break end
 if not _llIlIlIIll then _llIIlIIIlI("\097\117\116\111\032\112\108\097\121\101\114\032\119\097\115\032\115\119\105\116\099\104\101\100\032\111\102\102"); break end
 if _lIlIIlIlII.songs >= _llIlIlIlIl then _llIIlIIIlI("\115\111\110\103\032\108\105\109\105\116\032\114\101\097\099\104\101\100"); break end
 if os.clock() - _lIlIIlIlII.startedAt > _IIIllllIIl * 0x3C then _llIIlIIIlI("\116\105\109\101\032\108\105\109\105\116\032\114\101\097\099\104\101\100"); break end
 local _IIIllIllII = _IllIlIllII if _llIIIIlIII(_IIIllIllII) then if (_IIIllIllII.finished or _IIIllIllII.failed) and not _lIlIllllII[_IIIllIllII] then _lIlIllllII[_IIIllIllII] = true task.delay(_lIlIIIIlII, function () if _lIlIIlIlII.on and not _IIIllIllII.exited then pcall( function () _IIIllIllII:exit() end
 ) end
 end
 ) end
 else if not (_lIIIllllII and capOpts and _lIIIllllII.Parent) then if _lIlIIlIlII.songs == 0x0 then if not _lIlIIlIlII.warned then _lIlIIlIlII.warned = true; _lllIllIlII("\080\108\097\121\032\111\110\101\032\110\111\114\109\097\108\032\115\111\108\111\032\115\111\110\103\032\121\111\117\114\115\101\108\102\032\102\105\114\115\116\044\032\115\111\032\073\032\099\097\110\032\099\111\112\121\032\104\111\119\032\116\104\101\032\109\101\110\117\032\115\116\097\114\116\115\032\105\116\046", 0xA) end
 else _llIIlIIIlI("\116\104\101\032\109\101\110\117\032\115\099\114\101\101\110\032\105\115\032\103\111\110\101") break end
 else local _IlIIllllIl, err = _IllIlllllI() if not _IlIIllllIl then _llIIlIIIlI(err); break end
 task.wait(_lIlIIlIlII.songs == 0x0 and 0x1 or _IIIllIIlll) if not _lIlIIlIlII.on or _lIlIIlIlII.gen ~= gen then break end
 local _lllllIllll = false local _IIlllllllI = _IIIIlIIlll() if #_IIlllllllI > 0x0 then _lllIIlIIll("\108\111\111\112\058\032" .. #_IIlllllllI .. "\032\115\111\110\103\040\115\041\032\115\116\105\108\108\032\097\108\105\118\101\032\098\101\102\111\114\101\032\115\116\097\114\116\105\110\103\032\116\104\101\032\110\101\120\116\032\111\110\101\032\045\032\099\108\111\115\105\110\103\032\116\104\101\109") for _, _IIlllIlIII in ipairs(_IIlllllllI) do pcall( function () _IIlllIlIII:exit() end
 ) end
 task.wait(1.5) if #_IIIIlIIlll() > 0x0 then _lllIIlIIll("\108\111\111\112\058\032\097\032\115\111\110\103\032\105\115\032\115\116\105\108\108\032\097\108\105\118\101\044\032\119\097\105\116\105\110\103"); _lllllIllll = true end
 end
 if not _lllllIllll then local _IllIlllllI if _IIIIllIIll then _IllIlllllI = _IlIIllllIl[_IlllIlllIl:NextInteger(0x1, #_IlIIllllIl)] else _llIIllIIll = _llIIllIIll % #_IlIIllllIl + 0x1; _IllIlllllI = _IlIIllllIl[_llIIllIIll] end
 local _IlIllIIlII = {} for k, _IllIllIIIl in pairs(capOpts) do _IlIllIIlII[k] = _IllIllIIIl end
 _IlIllIIlII.autoplay = false; _IlIllIIlII.practice = nil _lIlIIlIlII.songs = _lIlIIlIlII.songs + 0x1 _lllIIlIIll(string.format("\108\111\111\112\032\115\111\110\103\032\037\100\058\032\037\115\032\040\037\115\041\044\032\037\046\048\102\032\115\044\032\114\097\116\101\032\037\115", _lIlIIlIlII.songs, tostring(_IllIlllllI.Title), tostring(_IllIlllllI.Id), _IllIlllllI.Length / 0x3E8, tostring(_IlIllIIlII.rate or 0x1))) loopCall = true local _IllllIIlIl = {} for _, _IIlIllIlII in ipairs(_lIIIllllII:GetChildren()) do _IllllIIlIl[_IIlIllIlII] = true end
 local _lIlIlIIIIl = getthreadidentity or get_thread_identity or (syn and syn.get_thread_identity) or getidentity local _lllllllIll = setthreadidentity or set_thread_identity or (syn and syn.set_thread_identity) or setidentity local _IllllIIlIl if _lIlIlIIIIl then pcall( function () _IllllIIlIl = _lIlIlIIIIl() end
 ) end
 if _lllllllIll then pcall(_lllllllIll, 0x2) end
 local _lIIlllIllI, errS = pcall( function () return G.new(_lIIIllllII, _IllIlllllI, _IlIllIIlII) end
 ) if _lllllllIll and _IllllIIlIl then pcall(_lllllllIll, _IllllIIlIl) end
 loopCall = false if not _lIIlllIllI then _lllIIlIIll("\108\111\111\112\058\032\099\111\117\108\100\032\110\111\116\032\115\116\097\114\116\032\116\104\101\032\115\111\110\103\032\040\116\104\114\101\097\100\032\105\100\101\110\116\105\116\121\032" .. tostring(_IllllIIlIl) .. "\032\045\062\032\050\044\032\115\101\116\116\101\114\032" .. tostring(_lllllllIll ~= nil) .. "\041\058\032" .. tostring(errS)) for _, _IIlIllIlII in ipairs(_lIIIllllII:GetChildren()) do if not _IllllIIlIl[_IIlIllIlII] then pcall( function () _IIlIllIlII:Destroy() end
 ) end
 end
 _llIIlIIIlI("\099\111\117\108\100\032\110\111\116\032\115\116\097\114\116\032\097\032\115\111\110\103") break end
 if _IllIlIllII then _IIlIlllIII[_IllIlIllII] = true local _IIlIlIlIIl = _IllIlIllII local _llIIIIllII = _IIlIlIlIIl.exit if type(_llIIIIllII) == "\102\117\110\099\116\105\111\110" then _IIlIlIlIIl.exit = function (self, ...) _lllIIlIIll("\115\111\110\103\032\101\120\105\116\040\041\032\099\097\108\108\101\100\058\032" .. tostring(debug.traceback("", 0x2)):gsub("\092\110", "\032\124\032"):sub(0x1, 0x190)) return _llIIIIllII(self, ...) end
 end
 task.spawn( function () local _IlIIllllII = os.clock() while _lIlIIlIlII.on and _IIlIlIlIIl and not _IIlIlIlIIl.exited and os.clock() - _IlIIllllII < 0x190 do local _lIIllIIlIl, line = pcall( function () local _llIIllIlII = _IIlIlIlIIl.audioTime and _IIlIlIlIIl:audioTime() return string.format("\115\111\110\103\032\115\116\097\116\101\058\032\116\061\037\046\049\102\115\032\097\117\100\105\111\061\037\115\032\102\105\110\105\115\104\101\100\061\037\115\032\102\097\105\108\101\100\061\037\115\032\112\097\117\115\101\100\061\037\115\032\114\111\111\116\080\097\114\101\110\116\061\037\115\032\099\111\109\098\111\061\037\115", os.clock() - _IlIIllllII, tostring(_llIIllIlII), tostring(_IIlIlIlIIl.finished), tostring(_IIlIlIlIIl.failed), tostring(_IIlIlIlIIl.paused), tostring(_IIlIlIlIIl.root and _IIlIlIlIIl.root.Parent and _IIlIlIlIIl.root.Parent.Name), tostring(_IIlIlIlIIl.combo)) end
 ) _lllIIlIIll(_lIIllIIlIl and line or ("\115\111\110\103\032\115\116\097\116\101\032\101\114\114\111\114\058\032" .. tostring(line))) task.wait(0x3) end
 _lllIIlIIll("\115\111\110\103\032\119\097\116\099\104\101\114\032\101\110\100\101\100\058\032\101\120\105\116\101\100\061" .. tostring(_IIlIlIlIIl and _IIlIlIlIIl.exited) .. "\032\108\111\111\112\046\111\110\061" .. tostring(_lIlIIlIlII.on)) end
 ) end
 end
 end
 end
 end
 end
 local _IlIllIIIII = Instance.new("\083\099\114\101\101\110\071\117\105") _IlIllIIIII.Name = "\067\097\100\101\110\099\101\065\117\116\111\080\108\097\121\084\101\115\116"; _IlIllIIIII.ResetOnSpawn = false; _IlIllIIIII.DisplayOrder = 0x32 local _IlllIIIllI = pcall( function () _IlIllIIIII.Parent = (gethui and gethui()) or game:GetService("\067\111\114\101\071\117\105") end
 ) if not _IlllIIIllI or not _IlIllIIIII.Parent then _IlIllIIIII.Parent = _lIllIllIIl:WaitForChild("\080\108\097\121\101\114\071\117\105") end
 local _lIIlIIlIII = Instance.new("\070\114\097\109\101") _lIIlIIlIII.Size = UDim2.fromOffset(0xFA, 0x208); _lIIlIIlIII.Position = UDim2.new(0x1, -0x10E, 0.5, -0x104) _lIIlIIlIII.BackgroundColor3 = Color3.fromRGB(0x18, 0x18, 0x1E); _lIIlIIlIII.BorderSizePixel = 0x0; _lIIlIIlIII.Active = true; _lIIlIIlIII.Draggable = true _lIIlIIlIII.Parent = _IlIllIIIII Instance.new("\085\073\067\111\114\110\101\114", _lIIlIIlIII).CornerRadius = UDim.new(0x0, 0x8) local function _IIlIlIIIll(text, _IllIIlIlII, h, size) local _lllIIllIIl = Instance.new("\084\101\120\116\076\097\098\101\108") _lllIIllIIl.BackgroundTransparency = 0x1; _lllIIllIIl.Text = text; _lllIIllIIl.TextColor3 = Color3.fromRGB(0xE6, 0xE6, 0xF0) _lllIIllIIl.Font = Enum.Font.GothamMedium; _lllIIllIIl.TextSize = size or 0xE; _lllIIllIIl.TextXAlignment = Enum.TextXAlignment.Left _lllIIllIIl.Position = UDim2.fromOffset(0xC, _IllIIlIlII); _lllIIllIIl.Size = UDim2.new(0x1, -0x18, 0x0, h or 0x14); _lllIIllIIl.Parent = _lIIlIIlIII return _lllIIllIIl end
 _IIlIlIIIll("\067\097\100\101\110\099\101\032\065\117\116\111\080\108\097\121\032\084\069\083\084", 0x8, 0x16, 0x10) local _IIIIIlIlII = _IIlIlIIIll("", 0x1E, 0x12, 0xC) _IIIIIlIlII.TextColor3 = Color3.fromRGB(0xA0, 0xA0, 0xAF) local _IlIIlIIlll = {} local _IIIIIIlllI local function _IIIllIIlll() local _llIIIIlIII = 0x0 for _, k in ipairs(_lIlIllIIII) do _llIIIIlIII = _llIIIIlIII + math.max(_llIIIlllll[k] or 0x0, 0x0) end
 local _IlllIIIllI, why = _IIIlllIIIl() if not _IlllIIIllI then _llIlIlIIll = false end
 if _IIIIIIlllI then _IIIIIIlllI.Text = _llIlIlIIll and "\084\117\114\110\032\079\070\070\032\040\070\050\041" or "\084\117\114\110\032\079\078\032\040\070\050\041"; _IIIIIIlllI.BackgroundColor3 = _llIlIlIIll and Color3.fromRGB(0xC8, 0x46, 0x46) or Color3.fromRGB(0x46, 0x6E, 0xDC) end
 _IIIIIlIlII.Text = string.format("\037\115\032\032\124\032\032\116\111\116\097\108\032\037\046\048\102\037\037\032\032\124\032\032\037\115", _llIlIlIIll and "\079\078" or "\111\102\102", _llIIIIlIII, _IlllIIIllI and "\111\119\110\101\114\032\104\101\114\101" or ("\066\076\079\067\075\069\068\058\032" .. why)) end
 local function _IlIIIlIIlI(name, _IllIIlIlII, init, onSet) _IIlIlIIIll(name, _IllIIlIlII, 0x16) local _lIIIlIlIlI = Instance.new("\084\101\120\116\066\111\120") _lIIIlIlIlI.Size = UDim2.fromOffset(0x46, 0x16); _lIIIlIlIlI.Position = UDim2.new(0x1, -0x52, 0x0, _IllIIlIlII) _lIIIlIlIlI.BackgroundColor3 = Color3.fromRGB(0x2C, 0x2C, 0x36); _lIIIlIlIlI.TextColor3 = Color3.new(0x1, 0x1, 0x1) _lIIIlIlIlI.Font = Enum.Font.Gotham; _lIIIlIlIlI.TextSize = 0xE; _lIIIlIlIlI.Text = tostring(init); _lIIIlIlIlI.ClearTextOnFocus = false; _lIIIlIlIlI.Parent = _lIIlIIlIII Instance.new("\085\073\067\111\114\110\101\114", _lIIIlIlIlI).CornerRadius = UDim.new(0x0, 0x5) _lIIIlIlIlI.FocusLost:Connect( function () local _IllIllIIIl = tonumber(_lIIIlIlIlI.Text) if _IllIllIIIl then onSet(_IllIllIIIl) else _lIIIlIlIlI.Text = tostring(init) end
 _IIIllIIlll() end
 ) return _lIIIlIlIlI end
 local _IllIIlIlII = 0x38 for _, k in ipairs(_lIlIllIIII) do _IlIIlIIlll[k] = _IlIIIlIIlI(k .. "\032\037", _IllIIlIlII, _llIIIlllll[k], function (_IllIllIIIl) _llIIIlllll[k] = math.clamp(_IllIllIIIl, 0x0, 0x64) end
 ) _IllIIlIlII = _IllIIlIlII + 0x1A end
 _IlIIIlIIlI("\080\101\114\102\101\099\116\032\115\112\114\101\097\100\032\109\115", _IllIIlIlII, _lIIlllllIl, function (_IllIllIIIl) _lIIlllllIl = math.clamp(_IllIllIIIl, 0x0, 0xE) end
 ); _IllIIlIlII = _IllIIlIlII + 0x1A _IlIIIlIIlI("\066\105\097\115\032\109\115", _IllIIlIlII, biasMs, function (_IllIllIIIl) biasMs = math.clamp(_IllIllIIIl, -0xC, 0xC) end
 ); _IllIIlIlII = _IllIIlIlII + 0x1A _IlIIIlIIlI("\084\097\114\103\101\116\032\037\032\040\048\032\061\032\111\102\102\041", _IllIIlIlII, _IIlIIIllII, function (_IllIllIIIl) _IIlIIIllII = math.clamp(_IllIllIIIl, 0x0, 0x64) end
 ); _IllIIlIlII = _IllIIlIlII + 0x1A _IlIIIlIIlI("\084\097\114\103\101\116\032\115\112\114\101\097\100\032\043\047\045\032\037", _IllIIlIlII, targetSpread, function (_IllIllIIIl) targetSpread = math.clamp(_IllIllIIIl, 0x0, 0x14) end
 ); _IllIIlIlII = _IllIIlIlII + 0x1E local _llIllllIlI = Instance.new("\084\101\120\116\066\117\116\116\111\110") _llIllllIlI.Size = UDim2.new(0x1, -0x18, 0x0, 0x18); _llIllllIlI.Position = UDim2.fromOffset(0xC, _IllIIlIlII) _llIllllIlI.BackgroundColor3 = Color3.fromRGB(0x2C, 0x2C, 0x36); _llIllllIlI.TextColor3 = Color3.new(0x1, 0x1, 0x1) _llIllllIlI.Font = Enum.Font.GothamMedium; _llIllllIlI.TextSize = 0xD; _llIllllIlI.Parent = _lIIlIIlIII Instance.new("\085\073\067\111\114\110\101\114", _llIllllIlI).CornerRadius = UDim.new(0x0, 0x6) local function _IlIlIlIllI() _llIllllIlI.Text = "\084\097\114\103\101\116\032\105\115\058\032" .. (targetMode == "\097\099\099\117\114\097\099\121" and "\065\067\067\085\082\065\067\089" or "\083\067\079\082\069") end
 _IlIlIlIllI() _llIllllIlI.MouseButton1Click:Connect( function () targetMode = (targetMode == "\097\099\099\117\114\097\099\121") and "\115\099\111\114\101" or "\097\099\099\117\114\097\099\121"; _IlIlIlIllI(); _lllIIlIIll("\116\097\114\103\101\116\032\109\111\100\101\032" .. targetMode) end
 ) _IllIIlIlII = _IllIIlIlII + 0x1E local _lIIllllIII = Instance.new("\084\101\120\116\066\117\116\116\111\110") _lIIllllIII.Size = UDim2.new(0x1, -0x18, 0x0, 0x1A); _lIIllllIII.Position = UDim2.fromOffset(0xC, _IllIIlIlII) _lIIllllIII.BackgroundColor3 = Color3.fromRGB(0x2C, 0x2C, 0x36); _lIIllllIII.TextColor3 = Color3.new(0x1, 0x1, 0x1) _lIIllllIII.Font = Enum.Font.GothamMedium; _lIIllllIII.TextSize = 0xD; _lIIllllIII.Text = "\083\111\110\103\032\108\111\111\112\058\032\079\070\070"; _lIIllllIII.Parent = _lIIlIIlIII Instance.new("\085\073\067\111\114\110\101\114", _lIIllllIII).CornerRadius = UDim.new(0x0, 0x6) _lIIllllIII.MouseButton1Click:Connect( function () if _lIlIIlIlII.on then _llIIlIIIlI("\116\117\114\110\101\100\032\111\102\102"); _lIIllllIII.Text = "\083\111\110\103\032\108\111\111\112\058\032\079\070\070"; return end
 local _IlllIIIllI, why = _IIIlllIIIl() if not _IlllIIIllI then _IIIlIlIIIl("\102\097\105\108"); _lllIllIlII("\066\108\111\099\107\101\100\058\032" .. why, 0x8); _lllIIlIIll("\108\111\111\112\032\098\108\111\099\107\101\100\058\032" .. why); return end
 _llIlIlIIll = true _lIlIIlIlII.gen = _lIlIIlIlII.gen + 0x1 local _lIIIlIllIl = _lIlIIlIlII.gen _lIlIIlIlII.on = true; _lIlIIlIlII.songs = 0x0; _lIlIIlIlII.startedAt = os.clock(); _lIlIIlIlII.warned = false _lIIllllIII.Text = "\083\111\110\103\032\108\111\111\112\058\032\079\078" _lllIIlIIll(string.format("\108\111\111\112\032\115\116\097\114\116\101\100\058\032\109\097\120\032\037\115\032\115\111\110\103\115\032\047\032\037\115\032\109\105\110\044\032\115\111\110\103\115\032\037\100\045\037\100\032\115\044\032\037\115", tostring(_llIlIlIlIl), tostring(_IIIllllIIl), _IlllIIIIIl, _IIlIlllIlI, _IIIIllIIll and "\115\104\117\102\102\108\101\100" or "\105\110\032\111\114\100\101\114")) task.spawn( function () local _IlIIllllll, errW = xpcall(_IllIIIIlll, debug.traceback, _lIIIlIllIl) if not _IlIIllllll then _lllIIlIIll("\108\111\111\112\032\119\111\114\107\101\114\032\099\114\097\115\104\101\100\058\032" .. tostring(errW)); _llIIlIIIlI("\108\111\111\112\032\115\099\114\105\112\116\032\101\114\114\111\114") end
 end
 ) end
 ) task.spawn( function () while _IlIllIIIII.Parent do if not _lIlIIlIlII.on and _lIIllllIII.Text ~= "\083\111\110\103\032\108\111\111\112\058\032\079\070\070" then _lIIllllIII.Text = "\083\111\110\103\032\108\111\111\112\058\032\079\070\070" end
 task.wait(0x1) end
 end
 ) _IllIIlIlII = _IllIIlIlII + 0x20 local _lIlIlllIlI = Instance.new("\084\101\120\116\066\117\116\116\111\110") _lIlIlllIlI.Size = UDim2.new(0x1, -0x18, 0x0, 0x1A); _lIlIlllIlI.Position = UDim2.fromOffset(0xC, _IllIIlIlII) _lIlIlllIlI.BackgroundColor3 = Color3.fromRGB(0x2C, 0x2C, 0x36); _lIlIlllIlI.TextColor3 = Color3.new(0x1, 0x1, 0x1) _lIlIlllIlI.Font = Enum.Font.GothamMedium; _lIlIlllIlI.TextSize = 0xD; _lIlIlllIlI.Parent = _lIIlIIlIII Instance.new("\085\073\067\111\114\110\101\114", _lIlIlllIlI).CornerRadius = UDim.new(0x0, 0x6) local function _IlIIlIllll() _lIlIlllIlI.Text = "\066\097\116\116\108\101\115\058\032" .. (_llllllIIlI and "\079\078\032\040\097\099\116\115\032\105\110\032\098\097\116\116\108\101\115\041" or "\079\070\070") end
 _IlIIlIllll() _lIlIlllIlI.MouseButton1Click:Connect( function () _llllllIIlI = not _llllllIIlI; _IlIIlIllll(); _lllIIlIIll("\098\097\116\116\108\101\115\032" .. (_llllllIIlI and "\079\078" or "\079\070\070")) end
 ) _IllIIlIlII = _IllIIlIlII + 0x20 _IIIIIIlllI = Instance.new("\084\101\120\116\066\117\116\116\111\110") _IIIIIIlllI.Size = UDim2.new(0x1, -0x18, 0x0, 0x1E); _IIIIIIlllI.Position = UDim2.fromOffset(0xC, _IllIIlIlII) _IIIIIIlllI.BackgroundColor3 = Color3.fromRGB(0x46, 0x6E, 0xDC); _IIIIIIlllI.TextColor3 = Color3.new(0x1, 0x1, 0x1) _IIIIIIlllI.Font = Enum.Font.GothamBold; _IIIIIIlllI.TextSize = 0xE; _IIIIIIlllI.Text = "\084\117\114\110\032\079\078\032\040\070\050\041"; _IIIIIIlllI.Parent = _lIIlIIlIII Instance.new("\085\073\067\111\114\110\101\114", _IIIIIIlllI).CornerRadius = UDim.new(0x0, 0x6) local function _lIIIllIlII(_IllIllIIIl) if _IllIllIIIl then local _IlllIIIllI, why = _IIIlllIIIl() if not _IlllIIIllI then _llIlIlIIll = false; _IIIlIlIIIl("\102\097\105\108"); _lllIllIlII("\066\108\111\099\107\101\100\058\032" .. why, 0x8); _lllIIlIIll("\098\108\111\099\107\101\100\058\032" .. why); _IIIllIIlll(); return end
 end
 _llIlIlIIll = _IllIllIIIl _IIIIIIlllI.Text = _IllIllIIIl and "\084\117\114\110\032\079\070\070\032\040\070\050\041" or "\084\117\114\110\032\079\078\032\040\070\050\041" _IIIIIIlllI.BackgroundColor3 = _IllIllIIIl and Color3.fromRGB(0xC8, 0x46, 0x46) or Color3.fromRGB(0x46, 0x6E, 0xDC) local _lIIIllIIlI = {} for _, k in ipairs(_lIlIllIIII) do _lIIIllIIlI[#_lIIIllIIlI + 0x1] = k .. "\032" .. tostring(_llIIIlllll[k]) end
 _lllIIlIIll((_IllIllIIIl and "\079\078\058\032" or "\079\070\070\058\032") .. table.concat(_lIIIllIIlI, "\044\032") .. string.format("\032\124\032\115\112\114\101\097\100\032\037\046\049\102\032\109\115\044\032\098\105\097\115\032\037\046\049\102\032\109\115", _lIIlllllIl, biasMs) .. (_IIlIIIllII > 0x0 and string.format("\032\124\032\084\065\082\071\069\084\032\037\115\032\037\046\050\102\037\037\032\043\047\045\032\037\046\050\102", targetMode, _IIlIIIllII, targetSpread) or "")) _IIIllIIlll() end
 _IIIIIIlllI.MouseButton1Click:Connect( function () _lIIIllIlII( not _llIlIlIIll) end
 ) _lIlllIIIll[#_lIlllIIIll + 0x1] = _llllIIIllI.InputBegan:Connect( function (i, _IIIllIllII) if _IIIllIllII then return end
 if i.KeyCode == Enum.KeyCode.F2 then _lIIIllIlII( not _llIlIlIIll) elseif i.KeyCode == Enum.KeyCode.F3 then if getgenv and getgenv().__CAP_UNLOAD then getgenv().__CAP_UNLOAD() end
 end
 end
 ) task.spawn( function () while _IlIllIIIII.Parent do _IIIllIIlll(); task.wait(0x1) end
 end
 ) local _lIIlIlllII, lagSince = 0x0, nil task.spawn( function () while _IlIllIIIII.Parent and _IIIIIIIllI do task.wait(0.5) local _IIIllIllII = _IllIlIllII if _llIlIlIIll and _IIIllIllII and not _IIIllIllII.exited and not _IIIllIllII.finished and _IIIllIllII.lagPaused and not _IIIllIllII.lagCounting then lagSince = lagSince or os.clock() if os.clock() - lagSince >= 0x1 and _IIIlllIIIl() then _lIIlIlllII = _lIIlIlllII + 0x1 local _llIIIIlIlI, errc = pcall( function () _IIIllIllII:continueAfterLag() end
 ) _lllIIlIIll("\108\097\103\032\112\097\117\115\101\032\035" .. _lIIlIlllII .. "\058\032\112\114\101\115\115\101\100\032\067\111\110\116\105\110\117\101" .. (_llIIIIlIlI and "" or ("\032\040\102\097\105\108\101\100\058\032" .. tostring(errc) .. "\041"))) lagSince = nil end
 else lagSince = nil end
 end
 end
 ) if getgenv then getgenv().__CAP_UNLOAD = function () _llIlIlIIll = false _IIIIIIIllI = false _lIlIIlIlII.on = false for _, _IIlIllIlII in ipairs(_lIlllIIIll) do pcall( function () _IIlIllIlII:Disconnect() end
 ) end
 pcall( function () G.new = _IlIllllIll end
 ) if _IllIlIllII then pcall( function () _IllIlIllII.pressTime = nil end
 ) end
 if _llIIllllll then pcall( function () _llIIllllll:Stop(0.1) end
 ) end
 pcall( function () _IlIllIIIII:Destroy() end
 ) _lllIIlIIll("\117\110\108\111\097\100\101\100") _lllIllIlII("\085\110\108\111\097\100\101\100\046") end
 end
 _IIIllIIlll() _IIIlIlIIIl("\111\107") _lllIllIlII("\082\101\097\100\121\032\040\116\101\115\116\032\111\110\108\121\041\046\032\083\116\097\114\116\032\097\032\115\111\110\103\044\032\115\101\116\032\116\104\101\032\112\101\114\099\101\110\116\097\103\101\115\044\032\112\114\101\115\115\032\070\050\046", 0x8) _lllIIlIIll("\114\101\097\100\121\059\032\111\119\110\101\114\032" .. tostring(_lllllllIlI)) end
 )(...)
