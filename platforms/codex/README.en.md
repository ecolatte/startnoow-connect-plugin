# Codex

[简体中文](README.md) · [English](README.en.md) · [All platforms](../../README.en.md#installation)

## Installation

Use Git and a Codex CLI version that supports plugins. Run these commands from a terminal that can reach GitHub.

```sh
codex plugin marketplace add ecolatte/startnoow-connect-plugin
codex plugin add startnoow-connect@startnoow
```

After adding the marketplace, you can also open **Plugins** in the desktop app, select **StartNoow**, and install the plugin there.

[Download the v0.1.3 ZIP](https://github.com/ecolatte/startnoow-connect-plugin/releases/download/v0.1.3/StartNoow-Connect-Codex-0.1.3.zip) · [Codex plugin documentation](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)

## Sign-in and verification

Start a new Codex chat and follow the prompts to sign in to StartNoow. Approve access to Project, Custom, Finance, and Enterprise Records as needed. Try asking “Show the StartNoow projects I can access.”

Installation from the public repository, production sign-in, and calls to all four products were verified in Codex.

## Updates

Run `codex plugin marketplace upgrade startnoow` to refresh the marketplace.
