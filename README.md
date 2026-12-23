# RPG Meet

Prepare and run tabletop role-playing sessions at your [RPG Meet](https://rpgmeet.app) table from a conversation with Claude.

## Use it

Ask Claude to "prepare a one-shot for Green Oaks" or "be my session assistant". Claude asks what it needs, plans the session scene by scene and saves each scene at your table, in order, where only you see it: its background and music, your notes, and the NPC pictures and handouts the players see when it plays. Twists and late arrivals stay hidden from the players until you say so. It sets the game in your Play tab and its stats on your tile. During the session, say "next scene" or what the players do, or tap "Next" in the app: the background, the music and the board change, and Claude gives you a short cue.

The plugin holds the `game-master-assistant` skill and the RPG Meet connector (https://rpgmeet.app/mcp). Connect it from the plugin's page and sign in with your RPG Meet account.

## What the connector's tools can do in your name

The RPG Meet connector acts as you, at the tables you own or sat at, and only does what you could do yourself in the app. Besides reading the table, its tools can:

- **Show things to everyone at the table:** change the background, spotlight and shared music, add or change notes, pictures and tokens on the shared board, roll dice (the result is shown to all), and change the initiative order. Everyone at the table sees these changes.
- **Change your own setup:** your look, title, avatar, stats, voice, view and nickname at that table, and your characters there: save one, switch the one on your tile, or remove one.
- **Switch between campaigns:** list the table's gamesets (one per campaign), make a new one and open it for the whole table. Each keeps its own scenes, board, rolls, decks and everyone's characters.
- **Keep your saved scenes:** save, play, rename, change, reorder and remove scenes that only you see. Playing one changes the background and music and puts its pictures on the board for everyone. Where the chat can show it, the session plan appears as cards you can play from.
- **Find pictures and music:** search Wikimedia Commons for freely licensed pictures (credited in the picture's info) and pick from a list of checked music tracks. These only read.
- **Card decks:** draw, shuffle and turn the table's shared deck on or off.
- **Label your tables:** give a table a name that only you see in your list.
- **Post outside the table:** add or remove webhooks that send table events, such as rolls, to an address you choose, for example a Discord channel.
- **Delete things:** remove a board item, clear your pen strokes, remove an entry or clear the initiative order, reset your own setup, remove a saved scene, a character or a gameset. The `undo` tool puts back your last removal once.
- **Change access (paid tables you own only):** lock or unlock the table, let in or turn away people who are waiting, and remove a person from the call.

Apart from those webhooks, it cannot send messages or email or publish anything outside the table. It cannot take payments, create tables, or change other players' setups. Claude asks before removing or deleting anything.

## Data

Claude reads and changes your tables through the RPG Meet connector, as you, under the same rules as the app. Pictures given as links are fetched by RPG Meet and stored with the table. The plugin itself stores nothing.
