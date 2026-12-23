# Set up the environment

**NeoLoad 2026.3.0 or later.** As-code 3.1 is not compatible with the NeoLoad GUI or NeoLoad Web before 2026.3.0. Removing `schemaVersion` from the YAML does not make an older release accept the file.

Command options are in `neoload --help` and `neoload <command> --help`. The CLI repository is [neoload-cli](https://github.com/Neotys-Labs/neoload-cli/).

Work from the folder you unzipped. This page is the setup without an AI agent. With an agent, the [neoload-setup-design](../.claude/skills/neoload-setup-design/SKILL.md) skill checks and installs the same tools, plus the Playwright MCP server the agent uses to explore an application.

## Tools

| Tool | Required |
| --- | --- |
| JDK 21 | Yes. Not a JRE, and not a newer major. |
| Python 3 | Yes. Install `neoload` in a virtual environment. |
| Docker | When you run a test. `neoload docker` starts a controller and a Load Generator on this workstation. Both images must be the exact same version. |

```bash
python -m venv .venv
source .venv/bin/activate  # On macOS / Linux
# .venv\Scripts\Activate.ps1   # On Windows
pip install neoload
neoload --help
```

## Log in to NeoLoad Web

Log in once on this computer. The CLI stores the token in your user profile and reuses it after that.

```bash
neoload login
```

Options are in `neoload login --help`. This login is required to upload a project to NeoLoad Web, to run a test, and to run `checkvu` on a project that uses Secret vault variables. The check VU below does not need it.

## Run Check VU

From the unzipped folder:

```bash
neoload checkvu --output .neoload-design/runs/helloWorld/checkvu-output projects/hello-world/hello-world.yaml
```

`checkvu` validates the file with the latest as-code schema from the `v3` branch of `neoload-models`, then replays the user paths. A passing run prints a CheckVU result of OK and exits 0.

The report and the request dump are written under `--output`. That dump is not redacted.

## Editor

Declare the schema version and `$schema` in the as-code YAML so the editor shows validation, completion, and field documentation.

 - **Visual Studio Code and Cursor:** install the **YAML** extension from the marketplace.
 - **JetBrains IDEs:** right-click the directory that contains the YAML files and mark it as **Sources Root**.
