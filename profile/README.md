<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/petrilabs/.github/main/profile/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/petrilabs/.github/main/profile/banner-light.svg">
    <img alt="petri labs" src="https://raw.githubusercontent.com/petrilabs/.github/main/profile/banner-dark.svg" width="600">
  </picture>

  <br><br>

  Public developer tools and reproducible research instruments for software, data, and intelligent systems.

  <br><br>

  [Website](https://petri-labs.org/) · [Developer tools](https://petri-labs.org/tools/) · [Research](https://petri-labs.org/research/) · [Benchmark](https://petri-labs.org/bench/)
</div>

## Developer tools

| Instrument | What it reveals | Start |
|---|---|---|
| [piiscope](https://petri-labs.org/tools/piiscope/) | Personal data and privacy risk across files and databases | [GitHub](https://github.com/barissozudogru/piiscope) · `pip install piiscope` |
| [release-intel-mcp](https://petri-labs.org/tools/release-intel-mcp/) | Release context across commits, pull requests, issues, and contributors | [GitHub](https://github.com/barissozudogru/release-intel-mcp) · `npx -y @barissozudogru/release-intel-mcp` |
| [test-intel-mcp](https://petri-labs.org/tools/test-intel-mcp/) | Coverage gaps, likely test mappings, and test priority signals | [GitHub](https://github.com/barissozudogru/test-intel-mcp) · `npx -y @barissozudogru/test-intel-mcp` |
| [envdrift](https://petri-labs.org/tools/envdrift/) | Missing keys, type mismatches, and placeholders across environment files | [GitHub](https://github.com/barissozudogru/envdrift) · `npx @barissozudogru/envdrift` |
| [healthcheck-gen](https://petri-labs.org/tools/healthcheck-gen/) | A reviewable Docker health check inferred from an existing Dockerfile | [GitHub](https://github.com/barissozudogru/healthcheck-gen) · `npx @barissozudogru/healthcheck-gen` |
| [portscan-dev](https://petri-labs.org/tools/portscan-dev/) | The local processes listening on development and service ports | [GitHub](https://github.com/barissozudogru/portscan-dev) · `npx @barissozudogru/portscan-dev` |
| [dep-health](https://petri-labs.org/tools/dep-health/) | Dependency freshness, maintenance, deprecation, and adoption signals | [GitHub](https://github.com/barissozudogru/dep-health) · `npx @barissozudogru/dep-health` |

Each instrument has a focused page with capabilities, use cases, limits, package links, and public source where available.

## Research instruments

Five live model worlds share one experimental grammar: perturb a system, run seeded replicates, and measure what changed.

| World | System under observation |
|---|---|
| [origin](https://origin.petri-labs.org/) | Evolution and artificial life |
| [swarm](https://swarm.petri-labs.org/) | Collective motion and local rules |
| [morph](https://morph.petri-labs.org/) | Reaction diffusion and pattern formation |
| [market](https://market.petri-labs.org/) | Agent trading and price dynamics |
| [social](https://social.petri-labs.org/) | Opinion networks and polarization |

[petri-bench](https://petri-labs.org/bench/) tests whether model agents can investigate these systems through controlled experiments. The same experiment layer is available to MCP clients through [`petri-labs-mcp`](https://www.npmjs.com/package/petri-labs-mcp).
