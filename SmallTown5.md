Challenge-map SmallTown5

```lua
-- SmallTown5.lua - HaJo Gurt

-- Generate challenge-maps for trAInsported (maps for a single AI)


--[[
History:
Original from: ExampleChallenge.lua, SmallTown4.lua
2014-02-15	first version
2014-02-16	fixed map
2014-02-17 	fixed psx-gen: minimum travel-distance

For Documentation see:
* http://trainsportedgame.no-ip.org/maps.php
* https://github.com/Germanunkol/trAInsported/blob/master/MakingMaps.md
]]--

local ch = {}

ch.name = "Challenge-5"
ch.version = "4"		-- req. version of trAInsported

ch.maxTrains  =  1
ch.startMoney = 25	-- 1 train costs 25
ch.maxTrains  =  2

--[[ -- mapdata from SmallTown1:
local mapAuthor = "Germanunkol"
local maxX = 10
local maxY =  7
local _map1 =
	"CCCCh--___" ..
	"CHHChh-___" ..
	"CHHC---___" ..
	"CCCC#-CCCC" ..
	"__--#-CWHC" ..
	"__--##CSHC" ..
	"__--__CCCC"
]]--

--[[ -- mapdata from SmallTown4:
local mapAuthor = "maxxst  2013-07"
	-- from https://github.com/Germanunkol/trAInsported/pull/56

local maxX = 10
local maxY =  7
local _map4 =
	"CH-CCC-CCC" ..
	"CHSC-C-CWC" ..
	"CHCCCC-CCC" ..
	"C-C--C---C" ..
	"CCccCC-C-C" ..
	"C___--CCHC" ..
	"CCCCCCCCCC"
]]--

--[[  -- ? Crash
local maxX = 14
local maxY = 14
local _map =
	"Sc_H_HcH-H-c-" ..
	"cCCCCCCCCCCCc" ..
	"_ChhhHSHhhhC-" ..
	"_Ch-hHcHh-hC-" ..
	"_Ch-hHcHh-hC-" ..
	"_ChhhhShhhhC-" ..
	"cCcccS-ScccCc" ..
	"_ChhhHSHhhhC-" ..
	"_Ch-hHcHh-hC-" ..
	"_Ch-hHcHh-hC-" ..
	"cCCCCCCCCCCCc" ..
	"_c_H_HcH-H-cW" 
--     ....+....1....+....2

]]--

local mapAuthor = "hajo4  2014-02"

-- Inner town, outer ring. (The distance-measuring challenge :)

local maxX = 11
local maxY = 11
local _map =
	"CCCCCCCCCCC" ..
	"C---_c_--cC" ..
	"C-h-HcH-h-C" ..
	"C---HcH---C" ..
	"C-HHHSHHH-C" ..
	"CcccS-ScccC" ..
	"C-HHHSHHH-C" ..
	"C---HcH---C" ..
	"C-h-HcH-h-C" ..
	"Cc--_c_---C" ..
	"CCCCCCCCCCC" 
--     ....+....1....+....2


-- ##### ##### ##### ##### ##### ##### ##### ##### #####

-- create a new, empty map with known dimensions:
ch.map = challenges.createEmptyMap(maxX, maxY)

-- fill in mapdata:
x=1
y=1
for p = 1, string.len(_map) do
	s = string.upper( string.sub(_map, p,p) )
	if s == "#" then s = "C" end
	if s == "." then s = "_" end
	if s == "-" then s = "_" end
	if s == "_" then s = " " end
	if s == "W" then s = "STORE" end

	if s ~= " " then
	      ch.map[x][y] = s
	end
	if x >= maxX then
		x=1
		y=y+1
	else
		x=x+1
	end
end


local passengersRemaining = 8
local passengersCreated   = false
local startTime = 0
local maxTime   = 600

local startupMessage = "Welcome to Smalltown!\n"..
	"Transport the people around in Smalltown.\n"..
	"You have " .. maxTime .. " seconds!"

function ch.start()
	challenges.setMessage(startupMessage)
end

function manhattanDist(x1, y1, x2, y2)
    return math.abs(x1-x2) + math.abs(y1-y2)
end


function ch.update(time)
	if time > 3 and not passengersCreated then
		-- passenger.new( x, y, destX, destY )

		-- passenger.new( 1, math.random(4) , 10, math.random(4) + 3 )
		-- passenger.new( 4, math.random(4) ,  7, math.random(4) + 3 )

		destX = 9	-- Location of warehouse as destination
		destY = 2

	--Todo: provide several alternatives for creating passengers

		for i = 1, passengersRemaining do
			x1 = math.random(maxX)
			y1 = math.random(maxY)

			d,x2,y2 = 0,x1,y1
			while d<1.5 do	-- ensure some minimum travel-distance
				x2 = math.random(maxX)
				y2 = math.random(maxY)
				d=manhattanDist(x1, y1, x2, y2)
			end
			passenger.new( x1,y1, x2,y2 )
		end
		passengersCreated = true

	end

--challenges.setStatus("Map by "..mapAuthor.."\n" ..
	challenges.setStatus("Map "..ch.name.." by "..mapAuthor.."\n" ..
		math.floor(maxTime-time) .. " seconds remaining.\n" ..
		passengersRemaining .." passengers remaining.")

	if time > maxTime then
		return "lost", "Some passengers are still missing :-("
	end
	if passengersRemaining == 0 then
		return "won", "Well done !"
	end

end

function ch.passengerDroppedOff(tr, p)
	if tr.tileX == p.destX and tr.tileY == p.destY then		
		passengersRemaining = passengersRemaining - 1
	end
	challenges.removeMessage()	-- remove msgbox after first passenger is delivered
end

return ch

--.
```
