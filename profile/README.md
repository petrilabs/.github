<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/petrilabs/.github/main/profile/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/petrilabs/.github/main/profile/banner-light.svg">
    <img alt="petri labs" src="https://raw.githubusercontent.com/petrilabs/.github/main/profile/banner-dark.svg" width="600">
  </picture>

  <br/><br/>

  Each playground is a real-time simulation you can probe, measure, and experiment on -- directly in the browser. Nothing is hand-scripted: everything you watch arises from simple local rules. The unusual part is the hypothesis lab -- every playground runs replicated control-vs-treatment trials and reports effect sizes and p-values, in the browser, with no server and no account.

  <br/><br/>

  [![petri-labs.org](https://img.shields.io/badge/petri--labs.org-live-8888cc?style=flat-square&labelColor=0d0d1a)](https://petri-labs.org)
  [![petri-labs-mcp on npm](https://img.shields.io/npm/v/petri-labs-mcp?style=flat-square&label=petri-labs-mcp&labelColor=0d0d1a&color=8888cc)](https://www.npmjs.com/package/petri-labs-mcp)
  [![License: MIT](https://img.shields.io/badge/license-MIT-555555?style=flat-square&labelColor=0d0d1a)](https://github.com/petrilabs/petri-labs/blob/main/LICENSE)

</div>

---

### Playgrounds

All five are live, each on its own subdomain. Open a URL and the simulation is already running.

| | Playground | Domain | Status | What emerges |
|---|---|---|---|---|
| 01 | **origin** | [origin.petri-labs.org](https://origin.petri-labs.org) | `live` | Artificial life. Neural-network organisms evolve, hunt, and speciate through natural selection. |
| 02 | **swarm** | [swarm.petri-labs.org](https://swarm.petri-labs.org) | `live` | Collective intelligence. Flocking and order from three local boid rules. |
| 03 | **morph** | [morph.petri-labs.org](https://morph.petri-labs.org) | `live` | Pattern formation. Reaction-diffusion Turing patterns -- spots, stripes, mazes, spirals. |
| 04 | **market** | [market.petri-labs.org](https://market.petri-labs.org) | `live` | Emergent economics. Order-book agents generate bubbles, crashes, and fat-tailed returns. |
| 05 | **social** | [social.petri-labs.org](https://social.petri-labs.org) | `live` | Opinion dynamics. Agents on networks polarize, form echo chambers, or reach consensus. |

---

### Approach

Every playground follows the same three-mode structure:

- **Sandbox** -- Adjust parameters in real time and watch what happens.
- **Challenges** -- Structured puzzles with defined win conditions, run live on the simulation.
- **Lab** -- State a hypothesis in plain language. The lab designs a control/treatment experiment, runs N seeded replicates, and reports Wilcoxon / Holm-Bonferroni statistics, effect sizes, and confidence intervals -- no account, no network.

---

### For agents

The same experiment engine, exposed to LLM agents over the [Model Context Protocol](https://modelcontextprotocol.io):

```jsonc
// add to your MCP client (Claude Desktop / Code, Cursor, ...)
{ "mcpServers": { "petri-labs": { "command": "npx", "args": ["-y", "petri-labs-mcp"] } } }
```

An agent can `describe_model`, then `run_experiment` a control-vs-treatment contrast and get back the same statistical report the in-browser Lab produces -- deterministically. [`petri-labs-mcp`](https://www.npmjs.com/package/petri-labs-mcp) on npm.

---

### Stack

```
Rust              origin's simulation engine, compiled to WebAssembly
TypeScript        the swarm / morph / market / social engines, plus all UI and routing (no framework)
WebGL2 + Canvas2D real-time visualization
Cloudflare        edge deployment, hypothesis-lab API proxy, DNS
MCP + Node        petri-labs-mcp: the simulations as agent-callable, reproducible experiments
```

Nothing to install to explore. No accounts. Open a URL and the simulation is running.

---

<div align="center">

Built by [Baris Sozudogru](https://github.com/barissozudogru)

</div>
