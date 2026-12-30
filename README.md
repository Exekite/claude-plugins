# Exekite for Claude

Exekite is a game studio you use through Claude. Claude writes a game's design, game code and scenes; Exekite stores the game, runs automated checks and playtests in an isolated workspace, keeps each verified revision, and prepares preview links, source exports and release builds. Generated sprites, images and 3D models are made only for a game in your Exekite account, as inputs to its build.

This repository is the public source of the Exekite plugin. The plugin's folder, [plugins/exekite](https://github.com/exekite/claude-plugins/tree/main/plugins/exekite), holds the Exekite connector, `https://mcp.exekite.com/mcp`, and the skill that teaches Claude the Exekite workflow. The connector serves Claude the game-development guides. Its README says what the plugin does, what it needs and what it sends.

## Get started

[Connect your assistant](https://exekite.com/connect-your-assistant) explains how to use Exekite with Claude. You need an Exekite account; creating and editing games requires an Exekite plan that includes game creation, while listing, reading and playing your existing games do not.

When you connect, Exekite's consent page opens. Check that it names the Exekite account you mean to use, then choose which games Claude may use and which permissions it gets.

## Costs

Building, checking and playtesting a game count as build time on your Exekite account. When you ask for generated art, Claude gets a price quote for that exact request; the charge comes off your existing Exekite balance and is never more than the quoted maximum, and a generation that fails costs nothing.

## Disconnecting

You can see and disconnect each assistant in Exekite Studio under Account → Connected assistants. Removing the connector or the plugin in Claude does not end its access on Exekite's side, so disconnect it in Studio too.

## Privacy and support

Exekite is provided by Exepad LLC. See the [privacy policy](https://exekite.com/privacy), the [terms](https://exekite.com/terms) and [support](https://exekite.com/contact).

## License

The files in this repository are under the MIT license, except the Exekite name and logo, which are trademarks of Exepad LLC (see LICENSE). Using Exekite requires an Exekite account and is governed by the [Exekite terms](https://exekite.com/terms).
