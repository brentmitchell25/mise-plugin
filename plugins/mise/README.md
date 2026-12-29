# mise

A skill that teaches Claude how to write and review [mise](https://mise.jdx.dev/) project configuration.

Claude loads it when you mention mise, edit `mise.toml`, or work with file tasks. It covers:

- **Tasks:** TOML and file tasks, arguments through the `usage` spec, dependencies, freshness, output caching, retries, sharding, and remote runs
- **Environments:** variables, dotenv files, `MISE_ENV` profiles, templates, and secrets with fnox, SOPS, or age
- **Services and checks:** `[daemons]`, `mise doctor project`, hooks, and command wrappers
- **Configuration:** the file hierarchy, shared includes, 387 settings, monorepo workspaces, sandboxing, trust, and a deprecation calendar

The companion plugin `mise-tools` covers dev tools, lockfiles, machine bootstrap, dotfiles, and agent skills. Install both for full coverage of mise.

## Example

Ask Claude: "Add a deploy task that takes an environment and asks before it runs." It writes:

```toml
[tasks.deploy]
description = "Deploy the app"
usage = 'arg "<env>" help="Target environment" { choices "dev" "staging" "prod" }'
confirm = "Deploy to {{usage.env}}?"
run = './scripts/deploy.sh "${usage_env?}"'
```

## Install

```
/plugin install mise --marketplace brentmitchell25/mise-plugin
```

## What it runs and sends

The plugin contains Markdown reference files only. It has no hooks, commands, MCP servers, or scripts, and it sends nothing anywhere. It reads no credentials. The examples in it are configuration that Claude can suggest for your own project.

This is a community plugin. It isn't affiliated with the mise project.

## License

MIT
