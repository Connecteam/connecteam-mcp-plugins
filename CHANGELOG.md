# Changelog

All notable changes to this plugin will be documented here.

## 1.1.0

- Moved the plugin to Connecteam's own repository. Connecteam is now the author.
- Added a Grok manifest (`.grok-plugin/plugin.json`) and `.mcp.json`, so Grok Build can install the plugin from this repository.
- Added install steps for Grok Bot, Grok Build and Cursor to the README.

## 1.0.1

- Updated the description and README with text provided by Connecteam, added example prompts and the support contact.
- Replaced the logo with the Connecteam logo provided by Connecteam.

## 1.0.0 (initial release)

- Added the `connecteam` MCP server pointing at Connecteam's hosted Streamable HTTP endpoint (`https://mcp.connecteam.com/mcp`).
- Auth uses OAuth with Connecteam sign-in and dynamic client registration. No API key or client ID to configure.
