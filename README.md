# RPG Meet

Prepare and run tabletop role-playing sessions at your [RPG Meet](https://rpgmeet.app) table from a conversation with Claude.

## Use it

Ask Claude to "prepare a one-shot for Green Oaks" or "be my session assistant". Claude asks what it needs, plans the session scene by scene and puts the prep on your table's board hidden from the players: a note per scene, NPC pictures and handouts. It sets the game in your Play tab and its stats on your tile. During the session, say "next scene" or what the players do: Claude changes the background and the music, reveals the NPCs of that scene and gives you a short cue.

The plugin holds the `game-master-assistant` skill and the RPG Meet connector (https://rpgmeet.app/mcp). Connect it from the plugin's page and sign in with your RPG Meet account.

## What the connector's tools can do in your name

The RPG Meet connector acts as you, at the tables you own or sat at, and only does what you could do yourself in the app. Besides reading the table, its tools can:

- **Show things to everyone at the table:** change the background, spotlight and shared music, add or change notes, pictures and tokens on the shared board, roll dice (the result is shown to all), and change the initiative order. Everyone at the table sees these changes.
- **Change your own setup:** your look, title, avatar, stats, voice, view and nickname at that table.
- **Delete things:** remove a board item, clear your pen strokes, remove an entry or clear the initiative order, and reset your own setup. The `undo` tool puts back your last removal once.
- **Change access (paid tables you own only):** lock or unlock the table, let in or turn away people who are waiting, and remove a person from the call.

It cannot send messages or email, publish anything outside the table, take payments, create tables, or change other players' setups. Claude asks before removing or deleting anything.

## Data

Claude reads and changes your tables through the RPG Meet connector, as you, under the same rules as the app. Pictures given as links are fetched by RPG Meet and stored with the table. The plugin itself stores nothing.
