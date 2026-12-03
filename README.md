# Link Watcher MCP server

A .NET tool that runs an MCP server for watching URLs from bug reports, support issues and feature
requests, and reporting what changed at those URLs.

Status: work in progress.

Links on GitHub (issues and pull requests) and Bugzilla are checked by the server. Every other link is checked
by the AI agent, which reports back through the MCP tools.

## Install

Releases are published to the `zanuraki` GitHub Packages NuGet feed. The feed needs
authentication even for public packages, so add it once with a classic personal access token
that has the `read:packages` scope:

```bash
dotnet nuget add source https://nuget.pkg.github.com/zanuraki/index.json \
  --name zanuraki --username <github-username> \
  --password <token> --store-password-in-clear-text
```

`--store-password-in-clear-text` is required on Linux and macOS. Then:

```bash
dotnet tool install --global Zanuraki.Mcp.LinkWatcher
dotnet tool update --global Zanuraki.Mcp.LinkWatcher
```

Each push to `main` also publishes a prerelease (`<next-version>-ci.<run>`); install one with
`--prerelease` or `--version <version>`.

To try local changes, pack them under a prerelease version above the installed one and install from
the folder:

```bash
dotnet pack src/Zanuraki.Mcp.LinkWatcher -o ./nupkg -p:Version=0.1.1-local.1
dotnet tool update --global Zanuraki.Mcp.LinkWatcher --add-source ./nupkg --version 0.1.1-local.1
```

## Configure

```bash
link-watcher settings set data-path <dir>
```

Optional: set `GITHUB_TOKEN` in the environment for higher GitHub API rate limits.

## Register with Claude Code

```bash
claude mcp add --scope user link-watcher -- link-watcher mcp
```

## Build and test

```bash
dotnet build
dotnet test
```
