# agentcn/ui

<!-- project-family:start -->
> **Project family:** [UI Libraries](https://github.com/alvarovillalbaa#ui-libraries) · **Area:** Agent interfaces
<!-- project-family:end -->

**Show the moment an agent needs help.** Follow an agent through a run and pick the right interface for the next decision.

[Interactive example](docs/launch/index.html) · [Watch 30 seconds](docs/launch/demo.mp4) · [Five workflows](docs/launch/use-cases.md) · [Contribute](CONTRIBUTING.md) · [License](LICENSE)

[![agentcn/ui offline example showing approve a change](docs/launch/preview.png)](docs/launch/demo.mp4)

### Try the example

Download [index.html](docs/launch/index.html) with **Download raw file** and open it locally. Select **Approve a change**, then set **Run view** to **Review**. A draft needs a review surface before delivery. Save the example as JSON to inspect the inputs and result. The film shows this standalone example. No login, installation or API key is required.

This HTML exercise illustrates component choices. Explore the linked React demos to try the actual library.

### Get started

Install the published React package in your app. This exercise uses names from the original release. Check the version notes below before using source-only components.

```sh
npm install @alvarovillalbaa/agentcn-ui@0.1.0
```

## Project reference

Last updated: 2026-11-07

**Interfaces for apps that think.** An MIT-licensed React component library for AI-native apps: agent execution, human approvals, context, memory, artifacts, and evaluation.

Use a typed npm package, or copy editable source with a CLI. A Next.js website includes live demos, per-component API documentation, workflow blocks, and a visual installation configurator.

**Version 0.1.0 is available:** [React package](https://www.npmjs.com/package/@alvarovillalbaa/agentcn-ui), [source installer](https://www.npmjs.com/package/agentcn-ui), and [live documentation](https://agentcn-ui.vercel.app/). Production builds, focused tests, desktop/mobile browser checks, and public npm installs with React 18 and 19 pass.

That release evidence covers the original 16 components. Main adds four
source components requested in the brief: MultiInput, MemberPicker,
CreatableSelect and PricingTable. They are not included in the published 0.1.0
archives. Their [scope and behavior](docs/specs/brief-components.md) and current
[delivery evidence](docs/results/2026/10-29/brief-components.md) keep source,
hosted, interaction and future package-release proof separate.

The [requested-component CI packet](docs/results/2026/11-04/brief-components-checks.md)
passed all **42 cases once** on 4 November: 28 cases for the four new components
and 14 current-source React/CLI regressions. This is a locked React 19/jsdom and
disposable CLI profile, with native drawer behavior covered only by a local
dialog shim. The separate [eight hosted browser cases](docs/results/2026/11-05/hosted-browser-checks.md)
passed once on 5 November: all four demos at desktop/narrow widths, including
native dialog modality, keyboard/focus, real controlled-demo state and registry
source identity. Public npm0.2.0 consumers and a new npm release remain open;
the [release-readiness observation](docs/results/2026/11-05/release-readiness.md)
records the unverified npm transport/identity boundary. The
[5 November hosted browser packet](docs/proposals/hosted-browser-checks.md)
records that result. Its only demo change
adds an explicitly disabled MemberPicker example using the existing prop.

The additive **0.2.0 candidate** aligns both public packages and prepares
twenty-component archives. Its [archive and installed-consumer checks](docs/proposals/package-release-checks.md)
passed all **seventeen cases**, including React 18/19 strict TypeScript,
installed exports and packaged npm exec/npx/pnpm source installation.
[Reviewed archives are published on GitHub](https://github.com/alvarovillalbaa/agentcn-ui/releases/tag/v0.2.0-candidate.1).
The [accepted receipt](docs/results/2026/11-07/package-release-checks.md)
records verified cleanup and preserves both failed attempts. The temporary
workflow is retired. Public npm 0.2.0 publication remains pending.
Version alignment does not publish npm packages. The four source-only notices
remain until npm registry integrity and fresh public package-name consumers are verified.

## Try the twenty-component candidate

The [public GitHub archive path](docs/results/2026/11-10/public-archive-checks.md)
now has fresh React18/19 strict-consumer and npm exec/npx/pnpm URL checks.
This is the existing **0.2.0 candidate**, separate from npm's sixteen-component
0.1.0 release. In an existing React TypeScript app:

```sh
npm install --ignore-scripts --save-exact https://github.com/alvarovillalbaa/agentcn-ui/releases/download/v0.2.0-candidate.1/alvarovillalbaa-agentcn-ui-0.2.0.tgz
```

Use the package imports shown below. To own all twenty components' source:

```sh
npx --yes --package=https://github.com/alvarovillalbaa/agentcn-ui/releases/download/v0.2.0-candidate.1/agentcn-ui-0.2.0.tgz agentcn-ui init --yes
npx --yes --package=https://github.com/alvarovillalbaa/agentcn-ui/releases/download/v0.2.0-candidate.1/agentcn-ui-0.2.0.tgz agentcn-ui add --all
```

Review the generated configuration and files in your app. The
[release runbook](docs/runbooks/release.md#exact-reviewed-020-archives) lists the
unchanged archive hashes. npm0.2.0 publication remains pending;the current
source-only notices describe that npm boundary.

## Components

| Area               | Components                                    |
| ------------------ | --------------------------------------------- |
| Orchestration      | AgentRun, ToolCall, AgentHandoff, ModelRouter |
| Human control      | ApprovalRequest, PlanReview, Checkpoint       |
| Context and memory | ContextWindow, MemoryPanel, SourceStack       |
| Conversation       | PromptComposer, BranchPicker                  |
| Generation         | ArtifactPanel, StreamStatus                   |
| Observability      | TokenUsage, EvalScorecard                     |
| Inputs (source)    | MultiInput, MemberPicker, CreatableSelect     |
| Plans (source)     | PricingTable with a plan-review drawer        |

Components receive data and emit callbacks. Your application owns runtime execution, model calls, authorization, persistence, and state transitions. No API keys, AI SDK, Tailwind setup, or runtime service are required.

## Package installation

```sh
npm install @alvarovillalbaa/agentcn-ui
# or
pnpm add @alvarovillalbaa/agentcn-ui
```

```tsx
import "@alvarovillalbaa/agentcn-ui/styles.css";
import { ContextWindow } from "@alvarovillalbaa/agentcn-ui";

export default function Usage() {
  return (
    <ContextWindow
      capacity={128000}
      segments={[{ id: "conversation", label: "Conversation", tokens: 12000 }]}
    />
  );
}
```

Import styles once in the root layout. React 18.2 and 19 are supported. Individual entry points such as `@alvarovillalbaa/agentcn-ui/agent-run` are also exported.

## Own the source

```sh
npx agentcn-ui@latest init
npx agentcn-ui@latest add agent-run approval-request
# or
pnpm dlx agentcn-ui@latest init
pnpm dlx agentcn-ui@latest add agent-run approval-request
```

The CLI copies TypeScript and scoped CSS into your app. Configure palette, radius, density, component directory, and CSS path in `agentcn.json`. It bundles the registry and makes no network calls. Existing changed files require `--overwrite`; use `--dry-run` to inspect the write plan.

```sh
npx agentcn-ui@latest create my-agent --preset research --palette forest --yes
cd my-agent
npm install
npm run dev
```

Presets: `copilot`, `research`, `operations`. New projects use Next.js App Router. Generated examples are local demonstrations; connect callbacks to your backend.

## Develop locally

Requires Node.js 22+ and npm 10+.

```sh
npm install
npm run build:library
npm run dev
```

The default Next.js dev URL is `http://localhost:3000`. Visit `/components`, `/docs`, `/blocks`, and `/create`.

Run the local source installer without publishing:

```sh
node packages/cli/bin/agentcn.mjs init --cwd /path/to/your-app --yes
node packages/cli/bin/agentcn.mjs add agent-run --cwd /path/to/your-app
```

Prepare archives for local package installation:

```sh
npm run pack:release
# npm install /path/to/alvarovillalbaa-agentcn-ui-0.1.0.tgz
# npx /path/to/agentcn-ui-0.1.0.tgz --help
```

## Verification

```sh
npm run build:library  # Compile the React package and generate registries/API docs
npm run check:source   # Syntax, local imports, registry/doc coverage
npm test               # Disposable CLI installs and focused React interactions
npm run build:website  # Full production build; run when explicitly authorized
```

Source checks are not a Next.js build, browser QA, or accessibility certification. See [release evidence](docs/results/2026/10-15/public-release.md), [implementation evidence](docs/results/2026/10-15/initial-implementation.md), and [release procedure](docs/runbooks/release.md).

The new [machine receipt](docs/results/2026/11-04/brief-components-checks.json)
records checked source `6a3513353958fc02cc8f8dc08997e4a5f33d5ec7`, actual Node
24.21.0/npm 11.19.0 on Linux x64, successful React-library compilation and 20
generated registry entries. All 42 exact case names/statuses, 84 source vectors,
97 tracked identities, 23 child exits/group checks and owned cleanup passed.
These 20 generated entries do not change the published 0.1.0 archives.

The 4 November status edition changed only this README and the focused proposal
among its 84 checked inputs, leaving 82 exact at that edition. The later browser
preparation adds isolated acceptance tooling and the small disabled-member demo;
it does not relabel those bytes as the original 42-case source. Raw result JSON
and historical 72/84 seals remain preserved. Reproduce the appropriate checked
source rather than treating a later publication as another execution.

## Website hosting

Vercel hosts [agentcn-ui.vercel.app](https://agentcn-ui.vercel.app/) on Clous Team (Pro), connected to `main`. Set Root Directory to `apps/www`; its `vercel.json` installs and builds from the workspace root and serves `out`. Leave `NEXT_PUBLIC_BASE_PATH` unset. See [deployment evidence](docs/deployment.md).

## Workspace

- `packages/react` — component source, declarations, ESM exports, scoped styles
- `packages/cli` — dependency-free Node CLI and bundled component registry
- `apps/www` — Next.js site, component gallery, demos, docs, blocks, kit builder
- `catalog.mjs` — canonical catalog, presets, and palettes
- `scripts/build-registry.mjs` — generate source registries and docs from TypeScript
- `tests/integration` — local filesystem and mock UI behavior checks

Generated registries and component API docs come from the source. Rebuild them after component changes. Do not edit generated artifacts by hand.

## Inspiration and provenance

The source-ownership distribution model is informed by [shadcn/ui](https://github.com/shadcn-ui/ui), its [registry format](https://ui.shadcn.com/docs/registry/registry-json), and its [project creator](https://ui.shadcn.com/create). [Vercel AI Elements](https://elements.ai-sdk.dev/) informed the AI-interface focus. This implementation is original and does not vendor their component code. Package versions for the Next.js starter were checked against the npm registry on 2026-10-15.

## License

[MIT](LICENSE). Copyright 2026 Alvaro Villalba Perez.
