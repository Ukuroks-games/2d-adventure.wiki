# Getting Started

You can see [demo](https://github.com/Ukuroks-games/2d-adventure/blob/main/tests/demo/test.client.luau)

## Creating Game

```luau
local adventure2d = require(ReplicatedStorage.Packages["2d-adventure"])
local giflib = require(ReplicatedStorage.Packages.giflib)

local Game = adventure2d.Game
local Object2d = adventure2d.Object2d
local camera2d = adventure2d.Camera2d
local map = adventure2d.Map
local ExImage = adventure2d.ExImage
local player = adventure2d.Player2d
local gifInfo = adventure2d.GifInfo

local GameFrame = Instance.new("Frame")

local GAME = Game.new(
	GameFrame,
	player.new({
		["IDLE"] = {
			[""] = gifInfo.new(
				{ -- IDLE animation frames
					giflib.Frame.new(--[[ assetid ]], --[[ frame delay ]])
				}
			),
		},
		["Walk"] = {
			["Up"] = gifInfo.new(
				{
					--[[ Animation Frames ]]
				}
			),
			["Down"] = gifInfo.new(
				{

				}
			),
			["Left"] = gifInfo.new(
				{

				}
			),
			["Right"] = gifInfo.new(
				{

				}
			),
			["LeftDown"] = gifInfo.new(
				{

				}
			),
			["LeftUp"] = gifInfo.new(
				{

				}
			),
			["RightDown"] = gifInfo.new(
				{

				}
			),
			["RightUp"] = gifInfo.new(
				{

				}
			),
		},
		["Stay"] = {
			["Up"] = gifInfo.new(
				{
					
				}
			),
			["Down"] = gifInfo.new(
				{
					
				}
			),
			["Left"] = gifInfo.new(
				{
					
				},
			),
			["Right"] = gifInfo.new(
				{
					
				}
			),
			["LeftDown"] = gifInfo.new(
				{
					
				}
			),
			["RightDown"] = gifInfo.new(
				{
					
				}
			),
			["LeftUp"] = gifInfo.new(
				{
					
				}
			),
			["RightUp"] = gifInfo.new(
				{
                    
				}
			),
		},
	}, { X = --[[X speed]], Y = --[[Y speed]] }, Vector3.new(--[[Player width]], --[[Player height]], --[[Player height (physic)]])),
	map.new(Vector2.new(1, 1), camera2d.new(1) --[[ currently do not using ]], --[[Map background assetid]], {
        -- [[ Objects list ]]
    }, --[[ Player start position ]], --[[ Player size override ]])
)

GAME:Loading().Done:Wait()  -- wait of all assets loaded

GAME:Start() -- start game
```
