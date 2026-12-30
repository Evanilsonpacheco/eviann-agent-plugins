# Eviann Agent Plugins

[Versão em português](README.md)

Two **instruction-only Skill plugins** for ChatGPT and Codex, directed by Evanilson Pacheco to support software development, context management, finance, accounting, and Angolan tax work. Drafting and technical preparation were assisted by ChatGPT.

## Plugins

| Plugin | Skills | Import file |
| --- | ---: | --- |
| **Eviann — AI Efficiency** | 8 | [Eviann_AI_Efficiency.zip](dist/Eviann_AI_Efficiency.zip) |
| **Eviann — Engineering & Financial Intelligence** | 8 | [Eviann_Engineering_Financial_Intelligence.zip](dist/Eviann_Engineering_Financial_Intelligence.zip) |

### Eviann — AI Efficiency

`token-efficiency`, `context-management`, `task-execution`, `quality-assurance`, `research-efficiency`, `document-processing`, `project-continuity`, and `tool-selection`.

Guidance for selecting context, executing verifiable tasks, research, document handling, and quality checks. It does not measure or guarantee token or usage savings.

### Eviann — Engineering & Financial Intelligence

`software-architecture`, `code-review`, `database-security`, `automated-testing`, `deployment`, `financial-logic`, `accounting-validation`, and `angola-tax-compliance`.

Guidance for technical analysis, security, testing, and financial and accounting validation. The tax Skill requires checking current law and does not replace certification, professional review, or compliance evidence.

## Install in ChatGPT on the web

1. Download each ZIP from the table. Confirm that it contains `plugin.json` and eight `skills/<name>/SKILL.md` folders at the archive root.
2. Open **Plugins → Add ZIP file** in ChatGPT on the web, if available for your account, and import each archive separately.
3. Check **Installed** for both plugins and test a relevant Skill in a conversation. In Codex on the web, look under **Sources → Use plugins** when supported.

These plugins contain instructions only: no MCP servers, lifecycle hooks, executables, credentials, or external AI providers. Availability varies by plan and interface. Importing them on the web does not install software on your computer.

This public repository makes the files available for download; it does not publish the plugins in ChatGPT's public plugin directory.

## Layout and maintenance

Editable sources live in [`plugins/eviann-ai-efficiency/`](plugins/eviann-ai-efficiency/) and [`plugins/eviann-engineering-financial-intelligence/`](plugins/eviann-engineering-financial-intelligence/). Each archive in `dist/` corresponds to its version `1.0.0` source folder. After editing a Skill, update the manifest version, rebuild the ZIP, and check its nine files before importing the new version.

To remove a plugin, uninstall it from the Plugins settings. The ZIPs do not alter any `AGENTS.md` configuration.

## Validation status

ZIP integrity, manifests, eight `SKILL.md` files per package, and 16 unique Skill names were checked. Seeing the Skills in an account does not measure efficiency gains. Compare equivalent tasks for accuracy, omissions, elapsed time, and required corrections.

## Credits

Project direction: **Evanilson Pacheco**. Drafting and technical preparation with ChatGPT assistance.
