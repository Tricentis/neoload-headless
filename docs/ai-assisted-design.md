# Design with an agent

Unzip the archive and open that folder in Claude Code or Cursor. Both load the skills under `.claude/skills/`. The folder does not need to be a git checkout. Ask the agent to set up the workspace. It follows the `neoload-setup-design` skill, which covers [setup](setup.md) plus the Playwright MCP server, and installs what is missing. Do not read the skill files. They are the agent's procedure.

Then describe the application, the URL where it is running, and which design you want: a protocol user path, or a RealBrowser user path. The agent proposes the user paths before it writes YAML, then runs `neoload checkvu`. When that passes, it creates a test in NeoLoad Web on a static zone and uploads the project into it, deploys a controller and a Load Generator of the same version into that zone, and runs the test there. It then gives you the result link to open in NeoLoad Web.

Read [Secrets in a NeoLoad project](secrets.md) before you hand over accounts. For a browser-level test, read [Design a RealBrowser test](real-browser.md).
