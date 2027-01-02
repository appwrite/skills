# Appwrite Agent Skills

![License](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg?style=flat-square)
![Version](https://img.shields.io/badge/api%20version-2.8.2-blue.svg?style=flat-square)
[![X Account](https://img.shields.io/badge/follow-%40appwrite-000000?logo=x&style=flat-square)](https://x.com/appwrite)
[![Discord](https://img.shields.io/discord/564160730845151244?label=discord&style=flat-square)](https://appwrite.io/discord)

Appwrite skills for AI coding agents such as Claude Code, Cursor, Codex, GitHub Copilot, and Zed. Each skill gives the agent current, language-specific guidance for building with Appwrite: client setup, authentication, TablesDB queries, storage, realtime, functions, and the Appwrite CLI. The skills follow the [Agent Skills](https://agentskills.io) open standard.

![Appwrite](https://github.com/appwrite/appwrite/raw/main/public/images/github.png)

## Installation

Install the skills with the [Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add appwrite/skills
```

The CLI asks which skills to install, which agents should use them, and whether to install them in the current project or globally. To skip the prompts, pass the choices as flags:

```bash
npx skills add appwrite/skills --skill appwrite-typescript --skill appwrite-cli --agent claude-code --global --yes
```

Run `npx skills add appwrite/skills --list` to see every skill in the repository without installing anything.

If you use Claude Code, Cursor, or Codex, the Appwrite plugin for that tool bundles these skills together with the hosted Appwrite MCP server:

- [Claude Code plugin](https://github.com/appwrite/claude-plugin)
- [Cursor plugin](https://github.com/appwrite/cursor-plugin)
- [Codex plugin](https://github.com/appwrite/codex-plugin)

## Available skills

| Skill | Use it for |
| --- | --- |
| `appwrite-typescript` | Web, React Native, Node.js, and Deno apps |
| `appwrite-dart` | Flutter apps and Dart servers |
| `appwrite-kotlin` | Android apps and Kotlin/JVM servers |
| `appwrite-swift` | Apple platform apps and Swift servers |
| `appwrite-php` | PHP servers, including Laravel and Symfony |
| `appwrite-python` | Python servers, including Django, Flask, and FastAPI |
| `appwrite-ruby` | Ruby servers, including Rails and Sinatra |
| `appwrite-go` | Go servers |
| `appwrite-rust` | Rust servers |
| `appwrite-dotnet` | C# and .NET servers |
| `appwrite-cli` | The Appwrite CLI: project config, deployments, and code generation |
| `appwrite-review-status` | Reading Appwrite Review's current tier and open findings on a pull request |
| `appwrite-review-loop` | Fixing a pull request until Appwrite Review grades it Tier S |
| `appwrite-review-learn` | Saving a lasting review rule by replying on a finding |
| `appwrite-review-setup` | Configuring a repository's reviews with `appwrite.review.json` |
| `appwrite-review-threads` | Keeping agents from resolving review threads Appwrite Review clears itself |

## Usage

Agents load a skill automatically when a task matches its description. To make sure a specific skill is used, name it in your prompt.

### Prompt examples

#### TypeScript (server-side)

```text
Use the appwrite-typescript skill.
Create a Node.js script that uses Users service to create a user, then adds an initial profile row in TablesDB.
Use env vars for endpoint, project ID, and API key.
Include error handling and a small retry for transient failures.
```

#### TypeScript (web client)

```text
Use the appwrite-typescript skill.
Build a browser login flow with Account service:
- email/password signup
- email/password session login
- fetch current user
- logout current session
Return production-ready TypeScript code.
```

#### Python

```text
Use the appwrite-python skill.
Write a script that uploads a local file to Storage, then prints the file ID and a preview URL.
Use InputFile.from_path and catch Appwrite exceptions.
```

#### PHP

```text
Use the appwrite-php skill.
Create a service class that lists rows from TablesDB with Query.equal and Query.limit, and maps them to DTOs.
Prefer dependency injection for the Appwrite client.
```

#### Go

```text
Use the appwrite-go skill.
Implement a CLI command that creates a row in TablesDB, then reads it back and prints JSON output.
Use context timeouts and structured error messages.
```

#### Kotlin

```text
Use the appwrite-kotlin skill.
Generate Android repository code to paginate rows using cursor queries and expose a suspend function API.
Keep UI concerns out of the data layer.
```

#### Appwrite CLI

```text
Use the appwrite-cli skill.
Pull the functions in my project, add a new Node.js function that runs on a schedule, and deploy it.
```

#### Migration prompt (Databases -> TablesDB)

```text
Use the appwrite-typescript skill.
Migrate this existing Databases-based code to TablesDB APIs.
Keep behavior identical and list each API mapping you changed.
```

## Learn more

- [Appwrite skills documentation](https://appwrite.io/docs/tooling/ai/skills)
- [Appwrite MCP server](https://appwrite.io/docs/tooling/ai/mcp-servers)
- [Agent Skills specification](https://agentskills.io)

## Contribution

This library is auto-generated by Appwrite custom [SDK Generator](https://github.com/appwrite/sdk-generator). To learn more about how you can help us improve this SDK, please check the [contribution guide](https://github.com/appwrite/sdk-generator/blob/main/CONTRIBUTING.md) before sending a pull-request.

## License

Please see the [BSD-3-Clause license](https://raw.githubusercontent.com/appwrite/appwrite/master/LICENSE) file for more information.
