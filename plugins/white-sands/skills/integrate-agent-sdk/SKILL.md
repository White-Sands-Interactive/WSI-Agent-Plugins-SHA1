---
name: integrate-agent-sdk
description: >
  Connect a game the user is building to White Sands. Use when the user wants
  to connect a game, NPC, character, or pawn to White Sands, or mentions the
  White Sands agent player SDK.
---

# Connect a game to White Sands

Read the account with the White Sands MCP tools before writing code. Use `whoami` for the account, `list_games` and `get_game` for the game and character ids, and `list_models` before creating a character. Protocol version is 1. One socket can start every character in the game. Each session sends that character's id as `playerId`.

Never ask the person to paste a `pk_` secret into chat, and never read one from them. A new game receives its secret once from `create_game`; the person stores it outside this chat. If the game already has a key, leave that value with the person. Call `rotate_platform_key` only after they agree, and only to issue a new secret through the signed-in session. Do not commit a key.

Every SDK connects to White Sands by default. Leave the address out. Pass `platformUrl` from `whoami` only when the person wants another platform, such as one they run themselves. Do not point the SDK at the website origin.

## Which SDK

Detect the game's language and use the White Sands agent player SDK for it: Node or TypeScript, C# or Unity, Python, C++, or Roblox Luau. The five have the same features. If the SDK is missing from the game, tell the person and let them add it. Do not invent an API the installed version does not have.

Every SDK takes the platform key when the server is created, and takes the character's `playerId` and a goal when a session starts. Then the agent can take turns. Never set a private field.

Wrap the game's own character. The methods on that object are the tools the platform can call. A character must exist before a session starts; create one with `create_character` when the game has none, using a model from `list_models`.
