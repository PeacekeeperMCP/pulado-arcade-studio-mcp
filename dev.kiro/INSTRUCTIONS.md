# Pulado Arcade Studio Power

Official remote MCP server for Pulado Arcade Studio. Design, customize, play-test, and publish HTML5 browser arcade games through 35 MCP tools. Browse games, apply templates, edit player/enemy/level/power-up specs and mods, wire sprites and music, play-test drafts, and publish live pulado.app links.

## Authentication

Uses native Streamable HTTP (`https://www.pulado.com/mcp`) with OAuth 2.1 (RFC 9728 + RFC 8414 + DCR + PKCE `S256`). Sign in when Kiro prompts for OAuth authorization.

## Tools

- `list_games` (Read-only): Browse games in your authenticated Pulado Arcade Studio workspace.
- `get_game` (Read-only): Retrieve full metadata and specification summary for a game ID.
- `describe_game` (Read-only): Read the high-level design and configuration description of a game.
- `describe_mods` (Read-only): Inspect gameplay mods attached to a game.
- `describe_scene` (Read-only): Inspect level and scene composition details for a game.
- `describe_mechanics` (Read-only): Inspect player, enemy, and power-up mechanics for a game.
- `get_chat` (Read-only): Read studio design chat history for a game.
- `create_game` (Write (confirm)): Create a new HTML5 browser arcade game draft from a template or specification.

## Safety & Support

- Always prefer read-only inspection tools before proposing writes or credit-consuming operations.
- Privacy Policy: https://www.pulado.com/privacy
- Terms of Service: https://www.pulado.com/terms
- Support: `mcp@peacekeeper.com`
