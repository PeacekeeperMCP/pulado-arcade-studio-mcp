# Pulado Arcade Studio MCP

Connects Visual Studio Code (`>=1.101.0`, Desktop and Web) to the hosted Pulado Arcade Studio remote MCP server (`https://www.pulado.com/mcp`) over Streamable HTTP with OAuth 2.1 (DCR + PKCE `S256`).

- **Extension ID:** `peacekeeper.pulado-arcade-studio-mcp`
- **Setup & Docs:** [https://www.pulado.com/connect](https://www.pulado.com/connect)
- **Pricing:** Free to start; paid plans and usage credits apply for AI generation.

## Requirements

Requires **GitHub Copilot Chat** or another compatible VS Code chat agent that reads `vscode.lm.tools` and invokes tools via `vscode.lm.invokeTool`.

## Setup

1. Install this extension in VS Code `1.101` or later.
2. Run **`MCP: List Servers`**, select **Pulado Arcade Studio**, and click **Start Server**.
3. Complete the OAuth 2.1 browser sign-in flow and refresh tools in your chat agent.

## Tools (38)

`list_games`, `get_game`, `create_game`, `publish_game`, `get_credit_balance`, `describe_game`, `describe_mods`, `describe_scene`, `describe_mechanics`, `search_templates`, `pick_asset`, `apply_template`, `reset_game`, `update_settings`, `update_player`, `update_enemies`, `update_enemy`, `update_level`, `add_level`, `remove_level`, `move_level`, `update_layer`, `set_mod`, `update_powerups`, `set_sound`, `set_graphic`, `set_cutscene`, `set_wardrobe`, `set_scene_profile`, `clear_slot`, `generate_art`, `generate_music`, `generate_art_set`, `get_media_jobs`, `check_game`, `check_sprites`, `ask_agent`, `get_chat`

See [https://www.pulado.com/connect](https://www.pulado.com/connect) for full tool descriptions and usage guidance.

## Links & License

- **Privacy Policy:** [https://www.pulado.com/privacy](https://www.pulado.com/privacy)
- **Terms of Service:** [https://www.pulado.com/terms](https://www.pulado.com/terms)
- **Support:** [GitHub Issues](https://github.com/PeacekeeperMCP/pulado-arcade-studio-mcp/issues) · `mcp@peacekeeper.com`
- **License:** [MIT](https://github.com/PeacekeeperMCP/pulado-arcade-studio-mcp/blob/main/LICENSE)
