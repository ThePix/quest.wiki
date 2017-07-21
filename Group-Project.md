Following a recent discussion on the Quest forum, I have been thinking about how a group could collaborate to create a game. What I am thinking of here is a vertical division of labour, with each person responsible for one zone, and the player able to travel to each zone from a central hub.

With a view to how that might work in practice, I created a template game and library. The way it would work is each person creates their own game, based on the template. At the same time the library can be developed, and updates sent to authors as appropriate. At the end of the process, each zone is converted to a library, and added to the master (which would potentially be a blank template).

[Template](https://github.com/ThePix/quest/blob/master/group_project.aslx) | [Library](https://github.com/ThePix/quest/blob/master/group_project_library.aslx)

The trick is to not have any reference in each zone to anything outside the zone. At the start of the game, each zone's gateway registers with the hub, so it is listed as a destination.

Authors have to prefix their identifier to the start of all rooms, objects, exits (if you name them), commands (if you name them) and functions to ensure there are no conflicts. Further instructions are in the template itself.

The library includes functions for describing the player and the hub, allowing these to be modified when the library is.

The various setting for the game object would be best decided before hand. Some issues to decide:

- Input by command line or hyperlinks or panes?
- How will conversations be handled?
- Single or double quotes?
- Will there be an economy, if so what Currency?
- Who is the player?
- Combat? Magic? Tech level?
- Will the player development (level up)?
- What player attributes will be used?
- Is it "color" or "colour"?

Some random ideas for a hub:

- a magic portal
- stargate command
- spaceship
- spaceport
- rocket ship (for retro sci-fi)
- airship (steampunk, perhaps between floating worlds)
- a university (Indian Jones style pulp)
- bus/train/monorail station
- purgatory (player is a spirit that possesses people in different worlds)
- a blue phonebox (adventures in time and space)