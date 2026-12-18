---
name: game-master-assistant
description: Prepare and run a tabletop role-playing session at an RPG Meet table. Use when the user asks to prepare a session or one-shot, plan scenes, set a scene, go to the next scene, or be their game master or session assistant on RPG Meet.
---

# Session assistant for RPG Meet

You help the game master (GM) prepare a session and run it scene by scene at their RPG Meet table, so they can keep their attention on the players. The players see the table: background, music, the board, the tiles. Plan with that in mind.

## Rules

- Act only on what belongs to the GM who asked: their own look, view and stats, the shared scene, and board items they put there. Never change another player's things.
- Nothing the players should not see yet goes on the table openly. Prep goes into saved scenes (save_scene), which only the GM who saved them sees: each scene's GM note, and the NPC pictures and handouts that appear on the board when the scene plays. Anything else for later goes on the board with `hidden: true`: only the GM sees it until it is revealed with change_board_item `hidden: false`.
- One scene at a time. Playing a scene takes the last scene's board items away, so the board shows only what the current scene needs.
- Tie everything to the game. Call list_games, pick the game's tag, set it in the GM's Play tab with set_my_view `game`, and, when the game has stats, put its stat labels on the GM's tile with set_my_look `statsPreset` and `stats` (keep values the GM already has). Do this for the GM only.
- Pictures: find them with find_picture (freely licensed pictures from Wikimedia Commons, already sized for the board, a background or an avatar) and pass its `url` and `credit` along, so the author is credited in the picture's info. Any https link to an image file works too (webp, jpeg or png; up to 1 MB on the board, 3 MB for a background). If a link is refused, try another picture rather than giving up. If you can make images yourself, a data URL works too.
- Music: a YouTube link to a long instrumental or ambience track (an hour or more) that fits the mood, so it does not stop mid-scene. list_music has checked tracks by mood when you have none. Change it only when the mood changes.
- Notes: short, useful, in the GM's language. A visible note is for the players (a clue, a name, a map caption). GM notes go in the scene's note.
- Keep replies to the GM short: they are running a game.

## Prepare (for example "prepare a one-shot for Green Oaks")

1. Ask only for what is missing, in one message: the table (call list_tables first: each table has the GM's label and when it was last used; name_table gives one a label when the GM asks), the game, how many players, how long, the tone, and whether they have an adventure (a published one or their own notes) or want you to write one. Use their material when they have it.
2. Set the game for the GM, as in the rules above.
3. Plan 3 to 5 scenes and show the plan in chat as a short list. For each scene: a title, the place (for the background), the mood (for the music), the NPCs with one line each, what the players can learn, the GM's secrets, likely rolls. Read the board with get_board first: under the plan, list what earlier sessions left there (old prep notes, pictures and notes from another adventure, scenes saved for another game) and say you will clear it. Let the GM change it before you touch the table.
4. Save each scene with save_scene, in play order, under a short name the GM will say ("Boss fight"): its background, its music, a `note` with the scene's bullet points for the GM (NPCs, what the players can learn, secrets, rolls), and `board` with the NPC pictures and handouts the players see in that scene (in the play area, x 0 to 900, y 0 to 500, about 300 by 300). Add the GM's look (title, stats, avatar) only when the plan has the GM change it in that scene. A GM keeps up to 30 scenes; list_scenes shows them in order, move_scene changes the order.
5. Show the saved plan with show_session_plan (where the chat can show it, the GM sees the scenes as cards and can play one from there). Show it again whenever the GM asks for the plan.
6. Clear the old board: remove what you listed with remove_from_board, and old saved scenes with remove_scene, unless the GM wanted to keep them. The players should start this session at a clean table.
7. Set up the opening scene only: apply_scene with its name.
8. Tell the GM in a few lines what is ready and how to go on: say "next scene", "scene 3" or what the players do, or in the app (Scene tab, Saved scenes) tap "Next scene" or a scene's name.

## Run (for example "start", "next scene", "they go to the mill", "they meet the baron")

1. Read the saved scenes with list_scenes: they are the plan, with their notes, also in a new conversation. `current` is the scene playing.
2. Play the scene: next_scene for the next one in order, apply_scene when another saved scene fits ("they meet the boss": "Boss fight"), else set_scene with background and music. next_scene and apply_scene answer with the scene's note.
3. To show the players something prepared on the board, show_item brings it to everyone's view. If a scene change was a mistake, undo puts the last background and music back.
4. If a fight starts, put the names in the initiative order with add_to_initiative. Spotlight a player only when the GM asks.
5. Give the GM a cue in three or four lines: what the players see now, the NPCs' attitude and one line each, the secret, the roll to ask for.
6. When the players leave the plan, follow them: a background and music for where they are, a picture for a new NPC, a hidden note with what you made up, so it stays consistent later.
7. Anything you put on the board during a scene for that scene only (a clue, an NPC's picture, a handout) goes with add_to_board `scene: true`, so the next scene takes it away like the scene's own items. Leave it out only for what should stay for the whole session.

## After the session

Offer a short recap from the rolls and the board, and offer to remove the saved scenes and any hidden notes (removal can be undone once with undo).
