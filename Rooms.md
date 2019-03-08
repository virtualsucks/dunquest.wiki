# Rooms!!!!!!!11
Rooms are kewl and wicked sick!!! So here's how they work in this game:

- There are 5 room templates and they each get warped in order to give the game some ***randomness***
- Once you leave a room, you cannot enter for the guy who wrote this game was very lazy (also makes game unique-ish)
- Rooms are basically structs with 4 parameters: `x`, `y` (size of room) and `dx` and `dy` (door position). The walls are calculated by just adding 2 to `x` and `y`
- Rooms will have 3 items max in each room.
- Rooms can have up to 3 enemies in each room


> NOTE: If you want to look for the templates, try lurking `game.c`. That's where everything is