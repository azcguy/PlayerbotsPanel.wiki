# Useful links
https://wotlk.evowow.com/?currencies

https://warcraft.wiki.gg/wiki/BagID

https://warcraft.wiki.gg/wiki/InventorySlotID

# Bot Object
```lua 
bot.name = "Bot"
bot.selected = false -- internal addon state should probably be removed from data
bot.race = "HUMAN" -- filename
bot.class = "PALADIN" -- filename
bot.level = 1 -- int
bot.expLeft = 0.0 -- pct exp left to advance level, float 0.0-1.0
bot.talents = {
    dualSpecUnlocked = false,
    activeSpec = 1, -- int 1-2
    specs = {
        { -- spec 1
            primary = 1, -- index of the "primary talent tab" i.e. Balance
            tabs = {
                {
                    points = 0 -- points invested 
                },
                {
                    points = 0 
                },
                {
                    points = 0 
                }
            }	
        },
        { -- spec 2
            primary = 1,
            tabs = {
                {
                    points = 0 -- points invested 
                },
                {
                    points = 0 
                },
                {
                    points = 0 
                }
            }
        }
    }
}
bot.currency = {
	copper = 0,
	silver = 0,
	gold = 0,
	honor = 0,
	other = { -- table is expanded when bot learns about new currencies, access by currency ID
		121 = 0 -- Alterac Valley Mark of Honor
		341 = 7 -- Emblem of Frost
	}
}
bot.items = { -- currently equipped gear by slotId
	{}, -- 1
	{}, -- 2
	{}, -- 3
	{
		count = 1,
		link = "|cffffffff|Hitem:38:0:0:0:0:0:0:0:1|h[Recruit's Shirt]|h|r",
	}, -- and so on until slot 19
}
bot.bags = {
	1 = { -- default bag with 16 slots
		count = 0 -- how many items inside
		max = 16  -- how many items it fits
		link = nil -- default bag no link
		contents = {
			{
				count = 0 -- item count i.e. 10 arrows
				link  = "|cffffffff|Hitem:38:0:0:0:0:0:0:0:1|h[Recruit's Shirt]|h|r" -- item link
			},
			{} -- and so on
		}
	}
	2 = {
		count = 0 -- how many items inside
		max = 20
		link = "|cff1eff00|Hitem:41599:0:0:0:0:0:0:0:0\124h[Frostweave Bag]\124h\124r" -- link of the bag itself
		contents = {
			{
				count = 0 -- item count i.e. 10 arrows
				link  = "|cffffffff|Hitem:38:0:0:0:0:0:0:0:1|h[Recruit's Shirt]|h|r" -- item link
			},
			{} -- and so on
		}
	} -- and so on
}
bot.bank = { -- same as bags but for bank, 7 bags max
}
```