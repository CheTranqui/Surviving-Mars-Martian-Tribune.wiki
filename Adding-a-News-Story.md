To add a new story to a relevant section of the newspaper you will need to incorporate it in the following ways:

1.  What is going to trigger the story?  If it's a basic "do they have a dome yet?", then put it in OnMsg.NewDay, otherwise it might be OnMsg.TechResearched or maybe ColonistDied, ColonistBorn, or ColonistArrived.

2.  When creating the function for the proper story itself, always start it with a true/false check to confirm if the story has already been sent or not.  If it isn't true then...  check for the story's prerequisites.

> -- triggered via ColonistBorn

> function MTFutureExpansionStory()

> 	if MTFutureExpansionStorySent ~= "true" then

> 		if #UICity.labels.Colonist > 250 then

> 			MTFutureExpansion = {}

> 			MTFutureExpansion["title"] = T{"Successful Martian Colony Brings Hope"}

> 			MTFutureExpansion["story"] = T{"     Our beautiful Martian colony, that started many sol ago has brought hope to humanity, inspiring her to look beyond, unto other planets, with a desire to colonise other rocks within the Milky Way. Most of the impetus at the moment are for colonisation of the moon, Europa, Venus and Jupiter.  Russia has stated that it would consider trying to colonise Pluto, though this was before realising Russia is already bigger then the icy dwarf planet."}

> 			table.insert(g_MTTopPotentialStories, MTFutureExpansion)

> 			MTFutureExpansionStorySent = "true"

> 		end

> 	end

> end
