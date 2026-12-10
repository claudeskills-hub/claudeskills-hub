### Skill Name
Craft Anything

### Short Description
Evidence-first investigation of shipped software with durable findings.

### Long Description
Craft Anything investigates how built and shipped software works across native executables, libraries, Electron apps, Android packages, .NET assemblies, WebAssembly, firmware, crash dumps, network captures, and web bundles. It records a brief, plan, hypotheses, findings, and handoff so an investigation can continue across context windows. Findings cite evidence IDs, and observed, derived, and inferred facts are kept distinct.

### Use Cases
- Native software: inspect an ELF, PE, or Mach-O target, then search functions and strings with evidence-backed findings.
- Web and desktop bundles: investigate Electron, `.asar`, JavaScript, or live web artifacts with the format-aware toolset.
- Secure investigation workflows: keep durable plans, hypotheses, unknowns, and handoffs while respecting consent gates for actions that run code.

### Installation
1. Download a signed desktop or CLI build from https://github.com/storytold/craft-anything/releases/latest, or clone the repository and run `cargo install --path apps/craft-anything-cli`.
2. Run `craft-anything-cli setup` and select the supported client.
3. Restart or reconnect the client, then use `crates/setup/src/skill.md` for the agent workflow.

Direct skill file:
https://github.com/storytold/craft-anything/blob/main/crates/setup/src/skill.md

### Examples
- Open a native executable with `core_target_open`, review the overview, and search function evidence before forming a claim.
- Open an Electron app or JavaScript bundle, inspect the packaged code, and record findings with stable evidence IDs.
- Study a website or shipped application, preserve the investigation plan, and hand the verified findings to a coding agent for rebuilding.

### Category
Development

### Tags
software-analysis, reverse-engineering, evidence, mcp, coding-agents, investigation, security

### Repository URL
https://github.com/storytold/craft-anything

### License
Apache-2.0

### Your Contact
https://github.com/gateszhangc
