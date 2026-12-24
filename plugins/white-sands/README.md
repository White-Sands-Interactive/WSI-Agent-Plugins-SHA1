# White Sands plugin

Sign in to your White Sands account from a coding agent, read your games and characters, and add the White Sands game SDK to a game you are building.

## What it includes

- A remote MCP server at `https://app.whitesandsint.com/api/mcp`.
- The `white-sands-account` skill, for signing in and reading your account.
- The `integrate-agent-sdk` skill, for adding the SDK to a Node, TypeScript, C#, Unity, Python, Roblox or Luau game.

The plugin ships no hooks, scripts or local servers. The SDK skill can guide your agent to install a published White Sands package into your game.

## Signing in

Your browser opens the White Sands login page, and a consent screen asks you to approve the agent. The agent never asks for your password. Key rotation is off unless you allow it. You can revoke a grant in Settings, under Coding agents.

## Data sent and received

The plugin talks to `app.whitesandsint.com`. Your agent sends the arguments of the tools it calls, such as a game id or the details of a game or character to create. The server can return your name, email, plan, remaining allowance, credit balance, games, characters, models, token usage and recent sessions. Anything returned becomes part of your conversation with your coding agent.

A game you connect with the SDK talks to the White Sands platform URL, using your platform key.

## Platform keys

A new `pk_` key is shown once, from `create_game`. Store it yourself in an environment variable such as `WHITE_SANDS_KEY`. Do not commit it or paste it into the chat. If a game already has a key, the agent does not ask for it. Sign-in stays in the browser. Rotating a key disconnects running games and deletes that game's bring-your-own vendor keys.

## Privacy

See the [privacy policy](https://www.whitesandsint.com/privacy).
