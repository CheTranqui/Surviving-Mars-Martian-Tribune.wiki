To add a new story to the newspaper, you will need to incorporate it in the following ways:

## Defining the story trigger(s) and content.

1. What is going to trigger the story? Options here include:  
1.1. General daily story check? `OnMsg.MartianTribuneCheckStories()`  
1.2. Tech researched? `OnMsg.TechResearched(tech_status, city, first_time)`  
1.3. Colonist born? `OnMsg.ColonistBorn(colonist)`  
1.4. Colonist died? `OnMsg.ColonistDied(colonist, reason)`  
1.5. Colonist leaving Mars? `OnMsg.ColonistLeavingMars(colonist, rocket)`  
1.6. Colonist Earthsick, Starving, Freezing, Dehydrated, Suffocating, Homeless, Unemployed, Stressed Out? `OnMsg.ColonistStatusEffect(colonist, status_effect, bApply)` - If bApply is defined, status_effect is active. If bApply is nil, status_effect just ended. Status Effect will be one of: `StatusEffect_Earthsick`, `StatusEffect_Starving`, `StatusEffect_Freezing`, `StatusEffect_Dehydrated`, `StatusEffect_Suffocating` (inside a dome), `StatusEffect_Suffocating_Outside` (outside a dome), `StatusEffect_Homeless`, `StatusEffect_Unemployed`, `StatusEffect_StressedOut`, `StatusEffect_Irradiated` (Mirror Sphere mystery).  
1.7. Building Construction Complete? - Read below, do _not_ use OnMsg.ConstructionComplete(building) as it fires _before_ the building has been added to the UICity.labels.XXX categories, etc. You'll need to modify &lt;BuildingClass&gt;:GameInit() instead.  
1.8. Building Breakdown?  
1.8.1. OnMsg.MartianTribuneBuildingMalfunction(building) for random (usually idiot) breakages.  
1.8.2. OnMsg.MartianTribuneUnmaintainedBuildingBroken(building) for breakages due to lack of maintenance.  
2. What is the story?  
2.1. What data does it need (e.g. colonist name, building name, sponsor, leader title, leader name, etc.)  

Think also about things like `what if someone loads this into a pre-existing game for the first time`? Should the story become available? For example, a tech researched story is likely to need two triggers - one for when it was actually researched, and the general daily check. This means that if the story had conditions that were not met at the time when it was researched (e.g. needed colonists, but colonists hadn't landed yet), it will get added to the story lists later when the conditions for the story are met. It also means that if a player had done the research in their game before loading Martian Tribune for the first time, they can still get the story if they meet the conditions for it.

## Files

For a new story that is not related to or a prequel/sequel to an existing story, you'll need to add a new file in one of the Stories/&lt;category&gt; directories. These are currently separated depending on what the story is specifically about.

1. About a particular building: Stories/Building/&lt;BuildingClass&gt;.lua
2. About a colonist/spoken by a colonist/a colonist's actions or state: Stories/Colonist/&lt;StoryShortName&gt;.lua
3. About a drone: Stories/Drones/&lt;StoryShortName&gt;.lua
4. About life support (including food): Stories/LifeSupport/&lt;StoryShortName&gt;.lua
5. About tech researched: Stories/Research/&lt;TechId&gt;.lua
6. Anything else: Stories/General/&lt;StoryShortName&gt;.lua

After creating the new file, add the filename to the list of code files in both metadata.lua and items.lua (there's lots of examples in those files, just copy/paste/edit).

## Creating the file content

NOTE: Make sure that all functions and variables other than OnMsg or GameInit functions are declared as local. That stops us leaking data into the global namespace outside of the file it is declared in, greatly reducing the likelihood of causing an incompatibility with another mod. Our most likely incompatibility will be due to having to replace GameInit for some buildings - but we can minimize the likelihood that it is _our_ fault that things are incompatible even so.

1. At the top of the file, make a list of the story keys to use.
    ```lua
    local Key1 = "StoryOption1"
    local Key2 = "StoryOption2"
    ```
2. Create a function that checks the conditions for the story, and actually generates the story if those conditions are met.
    ```lua
    local function CheckStory()
    -- take a local copy of the global MartianTribune data for faster access.
        local MartianTribune = MartianTribune
        -- list of Sent stories, as a short-name to make the conditions easier to read.
        local Sent = MartianTribune.Sent
        -- has the first set of colonists arrived on Mars?
        local ColonistsHaveArrived = MartianTribune.ColonistsHaveArrived

        -- Check story conditions: sample for not yet generated and have at least 50 colonists
        if not Sent[Key1] and not Sent[Key2] and ColonistsHaveArrived and #UICity.labels.Colonist >= 50 then
            -- Pick which story queue this should be added to, and give the function a short name
            -- for easy reading.
            local AddStory = MartianTribuneMod.Functions.AddSocialFreeStory
            -- For an either/or story, pick a random number 1 or 2
            local random_num = Random(1,2)

            if random_num == 1 then
                -- Collect any data needed for the story
                local LeaderName = MartianTribune.LeaderName

                AddStory({
                    key = Key1, -- story identifying key
                    -- Pick an unused number in Locales/English.csv for the title, and copy the English
                    -- translation into Locales/English.csv.
                    title = T{901XXXX, "Colonists Rejoice"},
                    -- Pick an unused number in Locales/English.csv for the story content, and copy the
                    -- English translation into Locales/English.csv
                    story = T{901XXXX, "     Yay, we have passed the 50 colonists mark! <LeaderName> throws a planetary party.", LeaderName = LeaderName}
                })
            else
                local Sponsor = MartianTribune.Sponsor
                local NumFounders = MartianTribune.Count.NumFounders

                AddStory({
                    key = Key1, -- story identifying key
                    -- Pick an unused number in Locales/English.csv for the title, and copy the English
                    -- translation into Locales/English.csv.
                    title = T{901XXXX, "Sponsor Praises Growing Colony"},
                    -- Pick an unused number in Locales/English.csv for the story content, and copy the
                    -- English translation into Locales/English.csv
                    story = T{901XXXX, "     <Sponsor> has praised the efforts of the colony on Mars that has seen it grow from the original <NumFounders> colonists to more than 50 now.", Sponsor = Sponsor, NumFounders = NumFounders}
                })
            end
        end
    end
    ```