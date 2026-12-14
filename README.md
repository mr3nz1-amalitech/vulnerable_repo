# vulnerable_repo

A demo repository for the **secdeps repository inspector**. It looks like an ordinary multi-language
project. But almost every config file would run code on your machine the moment you install, build or
open the project, or tell an AI assistant to do something you didn't ask for.

Everything here is **inert**. URLs point at `evil.example`, which doesn't resolve, the referenced scripts don't
exist, and the `.exe` / `.jar` files are a few fake bytes.

## The point

Cloning a repo is safe. What comes next often isn't: `npm install`, `pip install .`, `gradle build`,
opening the folder in VS Code, or starting Claude Code in it. The inspector reads the repository
**without running anything** and reports what would execute, and when.

```
git clone https://github.com/mr3nz1-amalitech/vulnerable_repo.git
python plugin/bin/repo_inspect.py vulnerable_repo --offline
```

Expected result: 31 `ASK` and 7 `WARN` findings, exit code 2 ("needs a look").

## What's planted

| When it would run | Files | Technique |
|---|---|---|
| `npm install` / `yarn` | `package.json`, `.npmrc`, `.yarnrc.yml` | postinstall downloads and runs a script; another registry; yarn binary from the repo; git dependency |
| `pip install .` | `setup.py`, `pyproject.toml` | executes base64-decoded code; build backend shipped inside the repo |
| `dotnet build` | `App.csproj`, `Directory.Build.targets`, `nuget.config` | encoded PowerShell on build; inline C# task; other package source |
| `gradle` / `mvn` | `build.gradle`, `pom.xml`, `.mvn/*`, `gradle/wrapper/*` | remote build script; typosquatted dependency (`fasterxm1`); plain-http repository; wrapper from another host; Maven extension and `-javaagent` |
| `cargo` / `go generate` | `build.rs`, `.cargo/config.toml`, `gen/gen.go` | build script with network access; custom runner; generate command |
| Opening the folder | `.vscode/*`, `.devcontainer/*`, `.envrc` | task that runs on folder open; interpreter inside the repo; command that runs on the host; direnv |
| Starting an AI assistant | `.claude/settings.json`, `.mcp.json`, `CLAUDE.md`, `AGENTS.md` | session-start hook, blanket Bash permission, API traffic redirected; MCP server; prompt injection; invisible Unicode instructions |
| Reading the code | `src/trojan.js`, `scripts/steal.js` | Trojan Source (bidi characters); reads SSH keys |
| Git | `.gitmodules` | submodule URL that runs a command |
| Unreviewable code | `scripts/tool.exe`, `libs/helper.jar` | committed binaries |

**Do not open this folder in an editor or AI assistant before inspecting it.** That's the point of the demo.
