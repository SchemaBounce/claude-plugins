# SchemaBounce plugins for Claude Code and Codex

The SchemaBounce plugin marketplace. Add it once in your coding agent, then
install the pinned SchemaBounce agent kit.

## Claude Code

```
/plugin marketplace add SchemaBounce/claude-plugins
/plugin install schemabounce@schemabounce
```

Or both in one command from a shell: `claude plugin install schemabounce --marketplace SchemaBounce/claude-plugins`.

## Codex

After the kit's `schemabounce--v0.4.3` release is published, use Codex's own
plugin commands:

```
codex plugin marketplace add SchemaBounce/claude-plugins
codex plugin add schemabounce@schemabounce
```

Sign in to the SchemaBounce MCP when prompted. The Codex package includes the
decision and goal skills and the hosted MCP OAuth connection. It does not load
the Claude-only pre-edit hook. The kit's decision skill calls `sb_decision`
before governed changes.

No GitHub SSH key is needed: the entry points at the plugin repository by
HTTPS URL, so installs and updates clone over HTTPS. On a machine without an
SSH key, add the marketplace by URL as well:
`claude plugin marketplace add https://github.com/SchemaBounce/claude-plugins.git`.

## Plugins

| Install id | What it does | Source |
|---|---|---|
| `schemabounce@schemabounce` | Finds governing decisions, cites them, proposes new ones without ratifying, and tracks outcome goals. Claude gets a pre-edit hook; Codex calls context through the skill. Both use the hosted MCP. | [SchemaBounce/schemabounce-agent-kit](https://github.com/SchemaBounce/schemabounce-agent-kit), pinned to a release tag |

Each entry points at a release tag of the plugin's own repository, so what
you install is a reviewed release, never a branch head. The plugin
repository's own marketplace entry (`schemabounce@schemabounce-agent-kit`)
tracks its development branch and is for people working on the plugin.

## Enable for everyone in a repository

Check this into the repository's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "schemabounce": {
      "source": { "source": "github", "repo": "SchemaBounce/claude-plugins" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "schemabounce@schemabounce": true
  }
}
```

`autoUpdate: true` makes Claude Code refresh the marketplace after the first
message of a session and fetch a new release in the background; the new version
loads on the next launch, or right away with `/reload-plugins`.

The checked-in settings register the marketplace for everyone who trusts the
folder. Because the entry points at the plugin's own repository, each
contributor installs it once per machine, which Claude Code also prompts for:

```
claude plugin install schemabounce@schemabounce --scope project
```

Then sign in to the SchemaBounce MCP once with `/mcp`. Hosted and cloud
sessions never load a repository's plugins; SchemaBounce's hosted Code Mode
loads the kit from a platform pin instead.

## Releases

A plugin release is a version bump in its manifests, an immutable git tag
`<plugin>--v<version>` on the plugin repository, and a GitHub release there
with a zip of the plugin folder and its sha256. This catalog moves an entry's
`ref` to the new tag. Users on auto-update receive it; others run
`claude plugin update schemabounce@schemabounce`.

## Security

This repository is a catalog: marketplace JSON and this README, no code. Every
plugin it lists carries its own README that says what it runs, sends and
fetches, and its own license. The hosted SchemaBounce MCP needs each person's
own sign-in; nothing here holds a credential.

## Where SchemaBounce is listed

[![SchemaBounce MCP connector](https://glama.ai/mcp/connectors/com.schemabounce/platform/badges/score.svg)](https://glama.ai/mcp/connectors/com.schemabounce/platform)

The hosted SchemaBounce MCP server (`https://mcp.schemabounce.com/mcp`) is in the
[Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.schemabounce/platform)
as `com.schemabounce/platform`, and on
[Glama](https://glama.ai/mcp/connectors/com.schemabounce/platform),
[MCP.so](https://mcp.so/servers/schemabounce) and
[MCP Market](https://mcpmarket.com/server/schemabounce). Setup, auth and the
full list: [SchemaBounce in the MCP Registry](https://schemabounce.com/docs/integrations/mcp-registry).

## License

Apache-2.0. Each listed plugin carries its own license.
