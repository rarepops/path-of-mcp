Path of MCP 2 is a fork of [Path of Building 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2), the offline build planner for Path of Exile 2. It adds a local MCP server, so that an AI client such as Claude can work on the build you have open: read its stats, search the passive tree, equip and craft items, change skills, try a change before making it, compare builds and search the trade site. Every number comes from Path of Building itself.

## Download

- **Path-of-MCP-2-Setup.exe** installs it next to the official Path of Building, without changing it. Both show the same builds.
- **Path-of-MCP-2-Portable.zip** needs no installing: extract it to a new folder and run `Path of Building-PoE2.exe`.
- **Path-of-MCP-2.mcpb** connects the Claude desktop app. Other clients need no download.

It runs on Windows. The installer is not signed, so Windows may say that it does not know it: click **More info**, then **Run anyway**. The MCP server is off until you turn it on; [the guide](https://github.com/rarepops/path-of-mcp-2/blob/path-of-mcp/docs/mcp.md#turning-it-on) shows how. Both copies update themselves from this repository.

## What's new in 0.28.1-mcp.1

This is the first release of Path of MCP 2. It has everything in [Filipe Cavalcante's version](https://github.com/filipecavalc/PathOfBuilding-PoE2-mcp) 0.28.0-mcp.2, which it is based on, and:

* Update to the official Path of Building 0.28.1
* Add a minimum Runic Ward to the trade tools, and show it for shields in the Trader
* Fix opening a build, or closing the Manage dialog, switching your active tree and sets
* Fix copying, renaming and deleting loadouts whose passive tree is of an older version
* Fix changes being lost after deleting the first loadout while it is active
* Show the download of an update as a percentage

## Credits

Path of Building is the work of the [Path of Building Community](https://github.com/PathOfBuildingCommunity) and its [contributors](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/graphs/contributors). The MCP server is the work of [Filipe Cavalcante](https://github.com/filipecavalc). Both are under the MIT licence, and so is Path of MCP 2.

Path of MCP 2 is a separate project, so please report its problems [here](https://github.com/rarepops/path-of-mcp-2/issues) and not to them. This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
