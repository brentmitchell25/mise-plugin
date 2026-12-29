# mise-tools

A skill that teaches Claude how to install tools and set up machines with [mise](https://mise.jdx.dev/).

Claude loads it when you add, pin, or upgrade tools, or when you set up a machine with mise. It covers:

- **Dev tools:** 20 backends and their options, lockfiles, shims, tool stubs, provenance checks, vulnerability audits, and SBOMs
- **Packages and dependencies:** `nix:` tools, native `[packages]`, `[deps]`, and upgrade pull requests
- **Machines:** `mise bootstrap` locally or over SSH, system packages, users, services, dotfiles, and dotfiles history
- **Images and skills:** OCI images with mise tools, and agent skills declared in `[skills]`
- **Accounts:** a separate git, gh, npm, and Claude Code login for each directory tree

The companion plugin `mise` covers tasks, environments, hooks, daemons, and settings. Install both for full coverage of mise.

## Example

Ask Claude: "Pin Node 22 and ripgrep for this project and lock them." It writes:

```toml
[tools]
node = "22"
"aqua:BurntSushi/ripgrep" = "latest"

[settings]
lockfile = true
```

## Install

```
/plugin install mise-tools --marketplace brentmitchell25/mise-plugin
```

## What it runs and sends

The plugin contains Markdown reference files only. It has no hooks, commands, MCP servers, or scripts, and it sends nothing anywhere. It reads no credentials. The examples in it are configuration that Claude can suggest for your own machine or project.

This is a community plugin. It isn't affiliated with the mise project.

## License

MIT
