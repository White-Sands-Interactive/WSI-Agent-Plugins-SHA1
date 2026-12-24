---
name: integrate-agent-sdk
description: >
  Add the White Sands game SDK to a game the user is building. Use when the
  user wants to connect a game, NPC, character, or pawn to White Sands, or
  mentions @whitesands/agent-player, WhiteSands.AgentPlayer, agent-player, or
  the Luau SDK.
---

# Integrate the White Sands SDK

Read the account with the White Sands MCP tools before writing code. Use `whoami` for `platformUrl`, `list_games` and `get_game` for the game and character ids, and `list_models` before creating a character. Protocol version is 1. One socket can start every character in the game. Each session sends that character's id as `playerId`.

Never ask the person to paste a `pk_` secret into chat, and never read one from them. A new game receives its secret once from `create_game`; the person stores it outside this chat. If the game already has a key, leave that value with the person. Call `rotate_platform_key` only after they agree, and only to issue a new secret through the signed-in session. Do not commit a key.

`platformUrl` from `whoami` is the platform WebSocket. Do not point the SDK at the website origin.

## Which SDK

Detect the game and use the matching SDK below. If the SDK is missing from the game, tell the person and let them add it. Do not invent an API the contract tests do not show.

- Node or TypeScript: `@whitesands/agent-player`. `platformUrl` is a public constructor option.

```js
import { AgentServer } from "@whitesands/agent-player";

const agents = new AgentServer({
  platformKey: platformKey,
  platformUrl: platformUrl,
});
const agent = await agents.start(pawn, {
  playerId: playerId,
  goal: "Walk forward",
});
const turn = await agent.turn();
```

- C# or Unity: SDK `WhiteSands.AgentPlayer`. The contract starts a session with `PlayerId` on `StartOptions`. Version 1.1 does not expose the platform URL on the public options. Use the public `PlatformKey` and `PlayerId`. If the installed version adds a public URL option, set the platform URL there. Do not copy a private-field override into the game.

- Python: SDK `agent-player`, imported as `whitesands.agent_player`. The contract passes `platform_key` to `AgentServer` and `player_id` to `start`. Version 1.1 has no public platform URL argument. Use the public key and player id. If the installed version adds a public URL option, set the platform URL there. Do not set a private attribute.

- Roblox or Luau: the WSI-Luau SDK from the platform contract. Construct it with `platformKey` and `platformUrl`, and pass `playerId` to `start`. Do not invent a source name.

```lua
local client = WSI.new({
  platformKey = platformKey,
  platformUrl = platformUrl,
})
local agent = client:start({
  playerId = playerId,
  goal = "Walk forward",
})
```

Wrap the game's own character. The methods on that object are the tools the platform can call. A character must exist before `start`; create one with `create_character` when the game has none, using a model from `list_models`.
