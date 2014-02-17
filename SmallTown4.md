Challenge-map SmallTown4

```lua
-- Smalltown4.lua - HaJo Gurt

-- Challenge-map for trAInsported (map for a single AI)
-- From: ExampleChallenge.lua / Smalltown1.lua

-- History:
-- 2014-02-15 - initial version
-- 2014-02-16 - fix: create psx with different start- and destination coords

-- Documentation see:
-- http://trainsportedgame.no-ip.org/maps.php
-- https://github.com/Germanunkol/trAInsported/blob/master/MakingMaps.md

local ch = {}

ch.name = "Challenge-4"
ch.version = "3"		-- req. version of trAInsported

ch.maxTrains  =  2
ch.startMoney = 25	-- 1 train costs 25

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

local mapAuthor = "maxxst  2013-07"
	-- from https://github.com/Germanunkol/trAInsported/pull/56

local maxX = 10
local maxY =  7
local _map =
	"CH-CCC-CCC" ..
	"CHSC-C-CWC" ..
	"CHCCCC-CCC" ..
	"C-C--C---C" ..
	"CCccCC-C-C" ..
	"C___--CCHC" ..
	"CCCCCCCCCC"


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


local passengersRemaining = 4
local passengersCreated   = false
local startTime = 0
local maxTime   = 360

local startupMessage = "Welcome to Smalltown!\n"..
	"Your job is to move all the people in Smalltown\n"..
	"to the store in the top right corner within " ..
	maxTime .. " seconds!"

function ch.start()
	challenges.setMessage(startupMessage)
end

function ch.update(time)
	if time > 3 and not passengersCreated then
		-- passenger.new( x, y, destX, destY )

		-- passenger.new( 1, math.random(4) , 10, math.random(4) + 3 )
		-- passenger.new( 4, math.random(4) ,  7, math.random(4) + 3 )

		destX = 9	-- Location of warehouse as destination
		destY = 2
		
		for i = 1, passengersRemaining do
			x2 = math.random(destX-1,destX+1)  -- area around store
			y2 = math.random(destY-1,destY+1)

			-- Todo: 
			-- check if spot is valid (e.g. next to rail)
			-- minimum distance between start and destination 
			-- create some VIPs (e.g. one for each AI)
			x1,y1 = x2, y2	 -- try until x,y are different 
			while x1 == x2 do	 --  for start and destination 
				x1 = math.random(maxX)
			end
			while y1 == y2 do
				y1 = math.random(maxY)
			end
			passenger.new( x1,y1, x2,y2 )
		end
		passengersCreated = true

	end

	challenges.setStatus("Map by "..mapAuthor.."\n" ..
		math.floor(maxTime-time) .. " seconds remaining.\n" ..
		passengersRemaining .." passengers remaining.")

	if time > maxTime then
		return "lost", "Some shoppers still missing..."
	end
	if passengersRemaining == 0 then
		return "won", "Well done !"
	end

end

function ch.passengerDroppedOff(tr, p)
	if tr.tileX == p.destX and tr.tileY == p.destY then		
		passengersRemaining = passengersRemaining - 1
	end
	challenges.removeMessage()	-- remove msgbox after first passenger delivered
end

return ch

--.
```
