# Design a RealBrowser test

Use a RealBrowser user path when the journey cannot be reproduced with protocol requests. The agent records the journey with Playwright and writes the YAML. You do not pilot the browser.

The action catalog is published on the `v3` branch of `neoload-models`:

https://github.com/Neotys-Labs/neoload-models/blob/v3/neoload-project/doc/v3/real_browser_actions.md

Setup beyond [the environment page](setup.md): Node.js, Playwright and Chromium, so the agent can record the journey, and the Playwright MCP server, so the agent can drive the browser. The agent installs them with the `neoload-setup-design` skill. The run from NeoLoad Web uses a controller and a RealBrowser Load Generator on this workstation, started with `neoload docker` on the exact same version. The generator uses the workstation network to reach the system under test. Flag details are in `neoload docker --help`.
