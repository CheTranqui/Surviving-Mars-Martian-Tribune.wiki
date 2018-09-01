To add a new story to a relevant section of the newspaper you will need to incorporate it in the following ways:

1.  What is going to trigger the story?  If it's a basic "do they have a dome yet?", then put it in OnMsg.NewDay, otherwise it might be OnMsg.TechResearched or maybe ColonistDied, ColonistBorn, or ColonistArrived.

2.  When creating the function for the proper story itself, always start it with a true/false check to confirm if the story has already been sent or not.  If it isn't true then...  check for the story's prerequisites.

```
function MTFightClubStory()
	if MTFightClubStorySent ~= "true" then
		if CountColonistsWithTrait("Renegade") > 0 then
			MTGetRenegade("set")
			MTRenegade = MTGetRenegade("name")
			MTRenegadePerson = MTGetRenegade("colonist")
			MTRenegadePerson:TogglePin()
			MTFightClub = {}
			MTFightClub["title"] = T{"They're Fighting, Stop Fighting!"}
			MTFightClub["story"] = T{"     Local outspoken dome inhabitant, "..MTRenegade.." was caught instigating several fights this weekend.  Rumor has it that he was trying to build interest in a club.  After sobering up overnight, the renegade was quoted as saying, 'What club? There is no club.'"}
			table.insert(g_MTSocialPotentialStories, MTFightClub)
			MTFightClubStorySent = "true"
			MTFightClub2("start")
		end
	end
end
```

3.  Finding the variables is one of the harder parts.  As you can see in the example above, not only did I have to check to make sure that a renegade was present, but I also had to create another function called "MTGetRenegade".  That function then has three different options - all of which are used in this story.  "Set" is only ever called once, by this story when it is first released.  That's the one that determines who the renegade actually is.  "name" collects that colonist's name as a text string, and "colonist" collects the actual colonist table so that we can perform the subsequent TogglePin() action on it.

4.  The story itself is actually a table, thus we need to initialize the table.  All story tables consist of two entities only:  "title" and "story".  Do note that the Title text is straight-forward, while the story-text is inserted 5 spaces.  I found this offset to be the most visually appealing option.

5.  table.insert(TABLE, STORYNAME):  There are 6 possible tables, they are:  g_MTTopPotentialStories, g_MTTopFreeStories, g_MTEngPotentialStories, g_MTEngFreeStories, g_MTSocialPotentialStories, g_MTSocialFreeStories.  These tables are accessed as Potential first, Free second.  The difference is that the Free ones are less related to the timing of the event, while the Potential require the story to be declared soon after the story is released into the pool (for instance, power shortage must be declared ASAP).

6.  Lastly, set the StorySent variable to "true" so that this story only enters the pool once and doesn't flood the paper with duplicate stories constantly.

7.  Is there more?  In this case, there is a follow-up story, so after all is said and done, that follow-up is prompted.  Here, it's a delay of several days, then this sequence begins again with a new, though related, story.

8.  Incorporating variables such as colonist name into the stories:  this is done by concatenation of the regular text with the variable.  The text string "Colonist.name" is above in MTRenegade, thus you see the text (always within the T{""}) as "inhabitant, "..MTRenegade.." was".  Using those periods and breaking out of the actual quoted text is what allows for concatenation within Lua.

9.  Two more things with variables:  you need the relevant popups to have the variable present within the popup function, AND within the text window's parameters.  Look at MTFrontPagePopup to see how that is done.  It's messy... but it works. :-)

10.  Don't forget to save any important variables, such as the StorySent one.  Do so at the end of the script under PersistantLoad and PersistantSave.  Also, be sure to set a default value for each variable in MTLoadVar.

...and that should be it!  Good luck!

p.s.  There are some variables that are available for everyone to use in any given story.  The leader's name (the chosen, colonist leader) is "MTLeader", and the sponsor is "MTSponsor".  The leader's title is "MTLeaderTitle".  It's always fun to reference these guys, to make the playthrough more memorable and unique!