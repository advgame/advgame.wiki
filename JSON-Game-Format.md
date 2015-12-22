Files that describe adventure games must be in the `.json` format.
They also must be located in the `/games/` directory.

### High-level attributes
  `name`: The name of the game, e.g. `"The Plot"`.

  `locations`: An object containing all the locations possible in the game.

  `constLocations`: An object containing locations that are always accessible.

  `doInit`: A string containing the command(s) to perform when the game is initiated.

  `initLocation`: A string containing the ID of the location in which the game begins.

  `inventory`: An array containing the items of which the player has possession.