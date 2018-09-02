The leader title is one of the first pieces of data that is set in the save game inside OnMsg.NewMapLoaded or OnMsg.LoadGame. This means that any custom titles need to be set prior to those two message functions being triggered.

I would suggest doing so in OnMsg.ModsLoaded.

```lua
function OnMsg.ModsLoaded()
    -- Check whether the Martian Tribune mod (id "lf1iELO") exists/is loaded.
    if Mods["lf1iELO"] ~= nil then
        -- Replace XXXX with the translation number.
        MartianTribuneMod.Functions.AddLeaderTitleForSponsor(
            -- Value of GetMissionSponsor().name for that Sponsor.
            "Jedi",
            -- Translated LeaderTitle to use for that Sponsor.
            T{XXXX, "Jedi Master"}
        )
    end
end
```