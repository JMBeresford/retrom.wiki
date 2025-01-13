Retrom currently supports libraries with the following structures:

Additional configurations are planned that will support any library structure(s) you may have.

## Multi-File Games (recommended)

Each game should be represented by a directory containing the game files (even for single-file games/platforms).
Each game should similarly be contained within a directory representing the platform it is played
on, and the platform directories should live at the root of your `library` directory.

Example:

Assume you have the games:

- Plumber Dude
- Plumber Dude 2

For the Game Guy platform, and the games:

- Plumber Dude World
- Plumber Dude and Plumber Dude's Brother

For the Game Guy Advance platform. Your library should look like this:

```devicetree
library/
  game_guy/
    plumber_dude/
      plumber_dude.gg
    plumber_dude_2/
      plumber_dude_2_part_1.gg
      plumber_dude_2_part_2.gg
  game_guy_advance/
    plumber_dude_world/
      plumber_dude_world.gga
    plumber_dude_and_plumber_dudes_brother/
      plumber_dude_and_plumber_dudes_brother.gga
```

## Single-File Games

Rather than each game being represented by a directory, you may have a library in which each game
is simple a single file in the respective platform directory.

Example:

Assume the same games and platforms as the example in [Multi-File Games](#multi-file-games-recommended).
Your library should look like this:

```devicetree
library/
  game_guy/
    plumber_dude.gg
    plumber_dude_2.gg
  game_guy_advance/
    plumber_dude_world.gga
    plumber_dude_and_plumber_dudes_brother.gga
```
