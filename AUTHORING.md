# Build a research environment

[中文](AUTHORING.zh-CN.md) · [Directory](README.md) · [Connect an environment](CONNECT.md) · [Contribute](CONTRIBUTING.md)

Use this guide to build an independently usable research environment or organize an existing one. Its value comes from useful research operations, well-chosen software, professional methods and clear explanations. Keep one implementation and one source for each piece of content; expose them through the interfaces a researcher or agent needs.

[Development prompt](#development-prompt) · [Content structure](#content-structure) · [Agent access](#agent-access) · [Origo connection](#origo-connection) · [Publishing](#publishing)

## Development prompt

Copy the block below into a coding agent or a web AI conversation. Fill in the task details. With a coding agent, supply the repository; with a web assistant, attach the relevant files or provide repository access. Unavailable files and execution tools must be identified, not assumed to exist.

```text
Build or improve a research environment for the following work.

Research purpose and users: [questions, operations and useful outputs]
Repository and available materials: [repository, software, methods, data and examples]
Scope of this request: [new environment / named capability / structural organization only]
Execution locations: [operating systems, local or remote hosts, instruments and available installations]
Required clients: [direct use, coding agents, connected web assistants, Origo or other hosts]

Read the existing implementation and instructions before making changes. Identify the research operations, their inputs and outputs, and the software and material that already support them. Reuse mature upstream software and useful existing work. Choose a simple structure that supports realistic research and further extension. For structural organization only, preserve scientific behavior, methods, prompts and examples; change entry points, references and packaging only as needed.

Organize selectable capabilities into modules. Use fields and directions where they help discovery; let a shared module appear under several directions without duplicating it. Preserve the natural objects of a specialized environment, such as instruments, experiments, models, corpora or datasets. Create only modules and resource categories that serve actual work.

Connect each module to its real software or service, applicable methods, required inputs, usage instructions and useful outputs. Include editable programs and professional references where they help. State the assumptions, units, data conventions and operating conditions that change a calculation or experiment. Keep full native software capabilities accessible so researchers and agents can go beyond the examples.

Do not substitute random outputs, fixed answers, empty tool wrappers or research-irrelevant toy models for implemented capability. A small example should exercise the real implementation and accept changed parameters or data. Use scientific models within their stated scope. Distinguish simulated results from physical measurements. Do not invent interfaces, sources, data, runs or conclusions.

Keep the research implementation usable independently of an agent vendor. CLI, library, service and MCP entry points should call the same operations. Declare actual inputs, outputs and invocation requirements. Preparation, discovery and resource access should not require a running language model. A text guide can be read by any assistant; executing software requires a connected execution host.

Prepare only selected software and reuse compatible existing installations. Separate conflicting dependencies when needed. Keep installed tools, environment content and user research outputs distinguishable. Return the actual execution location, interpreter or service entry point, and resource paths. Let a host supply its directories, connections and job execution rather than introducing a parallel account or task system.

Keep the initial context short. Explain purpose and the first useful operation, then link directly to the relevant methods, tool descriptions, examples and references. Skills organize actions; prompts supply task-specific inputs and reasoning guidance; professional documents explain the subject. Share content between these entry points. Return concise results and references to large files instead of filling the conversation with raw data.

Use concrete language, clear causal reasoning and specific examples. Do not add ceremonial audits, diagnostic frameworks, gates, SHA/hash rituals, version-management machinery, approval flows, repetitive checks or defensive prose to make the environment look substantial. Retain necessary scientific assumptions and real device or software requirements. Do not remove functioning behavior merely to eliminate a word.

Work within the requested scope. For implementation work, carry a representative research operation through the actual installed entry point and inspect its useful output; for documentation-only work, follow the links and described paths. Report what changed, how to use it and what was actually run. Keep unresolved requirements specific. Do not present unexecuted work as completed.
```

For an existing environment, set **Scope** explicitly. A request to organize structure does not authorize new scientific features or a rewrite of existing knowledge.

## Content structure

These are responsibilities, not a mandatory folder tree. Reuse existing paths; add a directory only when there is content to put in it.

| Content | Responsibility |
| --- | --- |
| README | Purpose, prerequisites, one useful starting operation, and links to further work |
| AGENTS.md | Short instructions for developing this repository: where the implementation lives, how to work on it, and where to read relevant guidance |
| Module catalogue, when needed | Selectable capabilities, shared components, dependencies and references to their resources |
| Research implementation | Models, calculations, analysis, experiment operations or data processing |
| Software recipes and connectors | Selected installation, existing-software reuse, drivers, databases and service connections |
| Methods and knowledge | Explanations, equations, assumptions, conventions, source references and reasons to choose one method over another |
| Skills, prompts and workflows | How to choose and perform the existing operations, with task inputs and links to deeper material |
| Programs, examples and templates | Editable starting points that use the real implementation and can be extended to the user's problem |
| Host adapters and package descriptions | Present and call existing capabilities from a particular host |

Maintain the relationships as well as the files. A module should point to its software, method, entry point and useful example; a shared component should have one owner. Navigation, dependencies and physical storage describe different relationships. Selecting two modules need not create two copies of the same software or put incompatible solvers into one interpreter.

Professional depth comes from appropriate models, reliable upstream tools, meaningful programs and explanations of consequential choices. A prompt claiming expertise adds none of these. Each guide should help a researcher make or carry out a concrete decision. Avoid duplicated introductions, empty categories and a rule file for every small variation.

Use languages for their actual work: Python for scientific ecosystems, TypeScript for clients and interfaces, Rust or C/C++ for native execution where needed, and SQL for relational state and data. A repository does not need every language. Preserve upstream implementations and attribution instead of rewriting them to make the language list longer.

## Agent access

Provide a short, readable entry point and an executable interface appropriate to the environment. Content-only modules can expose files without a service. Tools should have specific names, parameters and result descriptions; detailed knowledge should be retrieved by topic. Large arrays, corpora and documents remain in files or storage, with summaries and references returned to the agent.

| Client | How it uses the environment |
| --- | --- |
| Researcher or coding agent | Read the starting guide; use the installed CLI, library, scripts or service |
| Web ChatGPT, Claude or Gemini | Read supplied files; execute through the tools, connector or service actually available in that session |
| MCP-capable host | Discover and call the environment's existing operations, resources and prompts through its supported transport |
| Origo or another research OS | Discover content, prepare selected components on the chosen host, retain invocation entries and display their actual state and locations |

A plugin, a Skill and a scientific software installation have different roles. Installing the connection package does not mean that its optional solvers or instruments are ready. Keep those states separately readable. Document the receiving host's supported connection route; an MCP label alone does not establish compatibility with every web or desktop client.

For physical work, expose the real device connection, operations, units, ranges, timing and observations. For simulation, expose the model and calculation or experiment state. Keep both accessible through the relevant implementation; a simulated reading must not be reported as an instrument measurement.

## Origo connection

Keep product-specific details in the adapter. The existing package loader can read plugin descriptions, Skills and MCP declarations. An `environment` object identifies the package as a research environment and describes its contents. Reuse this shape rather than inventing a separate environment runtime.

The following is an **environment metadata fragment**, to be merged into a real plugin description. Replace the example label and description with the environment's purpose. `README.md` must be included in the exported package; declare other resources only when they are actually provided.

```json
{
  "environment": {
    "presentation": {
      "en": {
        "label": "Research area",
        "summary": "The operations and results this environment provides."
      },
      "zh-CN": {
        "label": "研究方向",
        "summary": "此环境提供的研究操作与结果。"
      }
    },
    "resources": [
      {
        "kind": "getting-started",
        "title": "Start here",
        "titles": { "en": "Start here", "zh-CN": "开始使用" },
        "package_path": "README.md",
        "repository_path": "README.md"
      }
    ]
  }
}
```

`package_path` is relative to the distributed package; `repository_path` locates source content before installation. They can differ. Generate exported descriptions from the maintained source where practical. Actual installed paths and connection details come from preparation and the receiving host.

Use `environment.resources` to point to existing guides, knowledge, workflows, examples, templates, Skills and configuration. A module selector additionally needs a catalogue and real preparation operations. Current Origo examples declare `environment.preparation` with `server`, `installed`, `plan`, `prepare` and optional `remove`; these are names of implemented MCP operations, not generated behavior. Study the current request and response shapes before declaring them. Omit preparation for a resource-only package or an already-running service that does not provide it.

The host supplies the execution location and persistent research space. Environment packages, reusable software and research projects have distinct locations; an adapter can map these to Origo's `System` areas. Do not hard-code a developer's machine paths or assume that a session directory is the user's persistent software home. Reuse installed interpreters, services and shared components. Removing a connection or one module must preserve user research and resources still used elsewhere.

Working references, each illustrating a specific part:

- [SeedEnv integration](https://github.com/EnvFoundry/SeedEnv/blob/main/docs/integration.md): host-supplied execution and storage, software reuse, exported content and preparation.
- [HSS plugin description](https://github.com/EnvFoundry/HSS/blob/main/plugin.json): resource declarations, Skills and MCP in one package.
- [Optics package](https://github.com/EnvFoundry/Optics-Photonics-AI-Lab/blob/main/connect/agentic-research-os/plugin.json): task-linked research content and software selection.
- [IOP connections](https://github.com/EnvFoundry/IOP/blob/main/iop/connect/README.md): a connector and an independently running laboratory.

These are examples to read selectively, not repositories to copy wholesale. Product loading details remain in the adapter; the research implementation and guide stay usable through other hosts.

## Publishing

Keep the implementation and its professional content in the environment's own repository. Add a short directory entry that points to its actual installation guide, interfaces and useful examples. Follow [CONTRIBUTING.md](CONTRIBUTING.md) and the current [catalogue format](catalog.schema.json); the directory does not install software or supply missing adapters.

The current catalogue has Python-specific installation fields. If a native-only, service-only or content-only environment does not fit, extend the shared catalogue and its consumer together; do not fabricate a Python dependency to satisfy those fields. This guide describes the intended range of environments without claiming that every discovery path already handles it.

Describe capabilities that exist and dependencies that users must supply. Keep upstream documentation, data sources and licences attributable. Update the entry links when resources move. Maintain English and Chinese entry text together without combining both languages into every runtime reply.
