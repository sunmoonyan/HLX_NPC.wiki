# How to create your NPC
go inside the `hlx_npc/lua/helix/plugins/hlxnpc/hlxnpc_config.lua` and create a new table for your preset inside the HLXNPC table : 

```lua
["example_1"] = {
    ["startdialogue"] = 1, -- The starting dialogue ID is 1

    ["dialogue"] = {
        [1] = { -- Dialogue ID 1
            ["text"] = "Hello how are you", -- The sentence spoken by the NPC
            ["args"] = {}, -- Custom arguments that can be injected into the text
            ["condition"] = function(ply) return true end, -- Condition to display this dialogue

            ["buttons"] = {
                [1] = { -- Button 1
                    ["text"] = "No.", -- Text displayed on the button
                    ["args"] = {}, -- Custom arguments for the button text
                    ["condition"] = function(ply) return true end, -- Condition to show this button
                    ["callback"] = function(ply) end, -- Function executed when the player selects this button
                    ["closedialogue"] = true, -- Whether to close the dialogue after selecting this button
                },

                [2] = { -- Button 2
                    ["text"] = "Yes.", -- Text displayed on the button
                    ["args"] = {}, -- Custom arguments for the button text
                    ["condition"] = function(ply) return true end, -- Condition to show this button
                    ["callback"] = function(ply) end, -- Function executed when the player selects this button
                    ["closedialogue"] = true, -- Whether to close the dialogue after selecting this button
                },
            }
        },
    }
},

```
```lua
ply:InteractNPC("example_2", 2) --open another sentence
```


