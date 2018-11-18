## Messages
* `MartianTribuneModLoaded`: sent to identify that the Martian Tribune Mod has been loaded in the game.
* `MartianTribuneCheckStories`: a daily check sent as a trigger for use in checking if the conditions in the game permit adding a story to the lists of possible stories to publish.
* `MartianTribuneInitializeStories`: a message sent the first time the Martian Tribune mod has been used with a game (either new game, or a save that hadn't had Martian Tribune mod active previously), so that any initial "filler" type stories can be added to the lists of possible stories to publish.
* `MartianTribuneFoundingLeader`: sent after selection of the first leader chosen for the colony from the founders.
* `MartianTribuneBuildingMalfunction`: sent after a building has broken down due to a malfunction (not lack of maintenance). Use `OnMsg.MartianTribuneBuildingMalfunction(building)` to get the malfunctioning building that the message relates to. Note: this is a best-attempt to identify the difference, as the game does not provide this information by default. Future changes in the game may break the ability to identify when a building has malfunctioned.
* `MartianTribuneUnmaintainedBuildingBroken`: sent after a building has broken down due to a lack of maintenance. Use `OnMsg.MartianTribuneUnmaintainedBuildingBroken(building)` to get the unmaintained building.

## Integration Functions
Integration functions are all stored in the `MartianTribuneMod.Functions` global. This global is _not_ saved to the user's save game, but is reinitialized during mod load (so that the newest version is always the version used).

### MartianTribuneMod.Functions.AddLeaderTitleForSponsor(sponsorName, title)
Function to register a custom leadership display title (e.g. "CEO") to use for a custom sponsor. This function should be used in `OnMsg.MartianTribuneModLoaded`. The `sponsorName` value should be the value returned for `GetMissionSponsor().name` for that sponsor. The title should be a translatable string. Predefined translatable strings in Martian Tribune are:
* T{9013500,"CEO"}
* T{9013501,"CFO"}
* T{9013502,"President"}
* T{9013503,"Prime Minister"}
* T{9013504,"Chairman"}
* T{9013505,"Oracle"}
* T{9013506,"Major General"}
* T{9013507,"COO"}

Alternatively, you can provide your own translation string & translations.

### MartianTribuneMod.Functions.AddXXXXStory(story)
The possible values for XXXX are:
* TopUrgent -- use sparingly, only for "**must** be next story published" stories.
* TopPotential -- publish soon
* TopFree -- publish anytime
* EngUrgent -- use sparingly, only for "**must** be next story published" stories.
* EngPotential -- publish soon
* EngFree -- publish anytime
* SocialUrgent -- use sparingly, only for "**must** be next story published" stories.
* SocialPotential -- publish soon
* SocialFree -- publish anytime

"Top" stories are the front-page headline stories, "Eng" stories are the Engineering page stories, and "Social" stories are the Social page stories.

The "story" parameter should match the [defined Story Fields](https://github.com/CheTranqui/Surviving-Mars-Martian-Tribune/wiki/Story-Fields-&-Custom-Story-Images).

### MartianTribuneMod.Functions.RemoveXXXXStory(story.key)
This set of functions use the same XXXX values as for the AddXXXXStory functions, and are used to remove a story that _had already been_ added to the lists of possible stories for publishing so that it does not get published.

### MartianTribuneMod.Functions.IsValidColonist(colonist)
Returns true if the given colonist is valid _and alive_.

### MartianTribuneMod.Functions.GetColonistWithoutTrait(trait_id, colonistList)
Find a random colonist who does not have the trait with the id `trait_id`, from within the provided list of colonists in `colonistList` (e.g. workers for a building, or colonists within a dome), or from all colonists in the colony if `colonistList` is not provided.

### MartianTribuneMod.Functions.GetColonistWithTrait(trait_id, colonistList)
Find a random colonist who does have the trait with the id `trait_id`, from within the provided list of colonists in `colonistList` (e.g. workers for a building, or colonists within a dome), or from all colonists in the colony if `colonistList` is not provided.

### MartianTribuneMod.Functions.GetColonistMatchingTraits(includeTraitList, excludeTraitList, colonistList)
Find a random colonist who has _all_ traits from the `includeTraitList` of trait ids and _none_ of the traits from the `excludeTraitList` of trait ids, from within the provided list of colonists in `colonistList` (e.g. workers for a building, or colonists within a dome), or from all colonists in the colony if `colonistList` is not provided. e.g. To get a colonist who is both Martianborn and a Celebrity and who is not an Idiot.

### MartianTribuneMod.Functions.GetRandomDroneName()
Picks a random drone from the colony, and returns that drone's `name` field (or `T{9013810, "Drone #<num>", num=1}` if no drones found).

### MartianTribuneMod.Functions.GetPopulatedDomes()
Returns the filtered list of Domes that have colonists living in them.

### MartianTribuneMod.Functions.GetPopulatedDomesWithoutPower()
Returns the filtered list of Domes that have colonists living in them and that are not currently powered.

### MartianTribuneMod.Functions.GetPopulatedDomesWithoutAir()
Returns the filtered list of Domes that have colonists living in them and that do not have enough air supply.

### MartianTribuneMod.Functions.GetPopulatedDomesWithoutWater()
Returns the filtered list of Domes that have colonists living in them and that do not have enough water supply.

### MartianTribuneMod.Functions.GetWorkers(workplace)
Flattens the list of shifts/workers from the given `workplace` building into a single list of workers, and then returns that flattened list.

### MartianTribuneMod.Functions.GetRandomWorker(workplace)
Picks a random worker from the given `workplace` building.

### MartianTribuneMod.Functions.RegisterStoryImage(storyKey, image)
Used inside `OnMsg.MartianTribuneModLoaded` to specify a custom image to display for the story with the given key if/when that story is published. See [Setting a custom image to display for the story](https://github.com/CheTranqui/Surviving-Mars-Martian-Tribune/wiki/Story-Fields-&-Custom-Story-Images#setting-a-custom-image-to-display-for-the-story) for more details on this function.