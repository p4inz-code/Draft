<p align="center">
  <img src="assets/brand/logo/primary/draft-logo-horizontal.svg" alt="DRAFT" width="360">
</p>

<p align="center"><strong>If you can't explain it to AI, show it to AI.</strong></p>

You sketch. The agent sees exactly what you sketched: not a screenshot, not a description you
typed after the fact, but the actual shapes, positions, and status of your canvas, live, as
structured data over MCP. Draw a level layout and ask an agent to spot the dead ends. Mark a
UI mockup's broken states and watch it fix them without writing a single sentence about where
they are. That's the whole idea: stop translating what's in your head into words for a model
that would understand it instantly if it could just *look*.

DRAFT is a cross-platform visual workspace built for exactly that handoff. It's especially
good for game and level design, but anything you'd normally sketch (software architecture, UI
mockups, storyboards, diagrams) works the same way.

DRAFT is **not** a drawing app, an AI image generator, a whiteboard clone, or an
Anthropic/Claude-specific plugin. It's the visual context layer that sits between what you
mean and what an AI agent can act on. See [docs/product.md](docs/product.md) for the full
picture.

## Status

DRAFT is in active foundation development (pre-v1). It's real, but not yet feature-complete.
The desktop app (`apps/desktop`, Tauri + React) already has a working infinite canvas: draw
and resize rectangles, ellipses, diamonds, lines, arrows, freehand strokes, and text; fill
colors; group/ungroup; undo/redo; import images/SVGs/video (reference-only); pan/zoom; save
and reopen a project. Illustrator-style tool shortcuts and grouped tool flyouts, a custom
frameless titlebar, and a Figma-style panel round out the chrome. Two real MCP transports
exist in `crates/draft-mcp` (stdio for any standard MCP client, plus a live local-socket
channel for the running desktop app), gated by a visible, revocable "Agent access" permission
control. See [docs/mcp.md](docs/mcp.md) for exactly what each transport can do today.

**Not ready yet:** `apps/web` is still a placeholder shell: the browser build doesn't talk to
a live desktop session ([ADR-016](docs/decisions/adr-016-web-desktop-bridge.md) has the
plan). Keyboard-only canvas use isn't supported (drawing/selecting/moving a shape currently
needs a pointer). See [ROADMAP.md](ROADMAP.md) for the full, honestly-tracked checklist of
what's done versus planned. Nothing here should be assumed finished just because it's
mentioned above.

## Repository layout

```
apps/
  desktop/     Tauri 2 + React desktop shell
  web/         Vite + React web shell (minimal, see ROADMAP.md)
crates/
  draft-core/      shared IDs, error types
  draft-project/   project format (read/write/migrate)
  draft-graph/     the Project Graph (applies operations to build state)
  draft-events/    the operation/event log
  draft-media/     asset metadata + content hashing
  draft-mcp/       MCP server (stdio + live local-socket transports, permission-gated)
  draft-security/  permission model + path-safety helpers
  draft-platform/  OS abstraction trait
packages/
  ui/              shared React components + design tokens
  canvas/          the custom canvas engine
  project-client/  typed wrapper around Tauri IPC calls
  shared/          TS types shared between frontend and the Rust core's JSON boundary
docs/              architecture, product, and process documentation
docs/decisions/    Architecture Decision Records (ADRs)
```

For *why* it's shaped this way, start with [ARCHITECTURE.md](ARCHITECTURE.md).

## Getting started

Prerequisites: Rust (stable, via [rustup](https://rustup.rs)), Node 22.13+, and
[pnpm](https://pnpm.io).

```bash
pnpm install
pnpm build
cargo build --workspace
```

Run the desktop app in development:

```bash
pnpm dev
```

Run tests:

```bash
pnpm test              # TypeScript packages (Vitest)
cargo test --workspace # Rust crates
```

Lint/format:

```bash
pnpm lint
cargo clippy --workspace --all-targets
cargo fmt --all
```

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md): high-level system design
- [docs/product.md](docs/product.md): what DRAFT is and isn't, and who it's for
- [docs/project-format.md](docs/project-format.md): the `.draft` project bundle format
- [docs/project-graph.md](docs/project-graph.md): the Project Graph model
- [docs/mcp.md](docs/mcp.md): the MCP server design
- [docs/agent-permissions.md](docs/agent-permissions.md): the agent permission model
- [docs/decisions/](docs/decisions/): ADRs for the significant technical decisions
- [ROADMAP.md](ROADMAP.md): what's built, what's next
- [SESSION_LOG.md](SESSION_LOG.md): dated narrative of each work session: decisions, bugs
  found and fixed, what got verified and how
- [CONTRIBUTING.md](CONTRIBUTING.md): development workflow
- [SECURITY.md](SECURITY.md): reporting a vulnerability

## License

DRAFT is free forever but not open source. It uses a source-available license: you can use it
for any purpose, including commercial work, and the source in this repository is there to read,
audit and contribute to, but not to redistribute or use in a competing product. See
[LICENSE.md](LICENSE.md) for the exact terms.

Created by **P4inz** (Atharva Patil).

---

<!-- SUPPORT-BLOCK:START -->
<div align="center">

### Support my work

I make these tools on my own and keep them free. If one helped you, you can chip in by UPI. Any amount.

<a href="https://p4inz-code.github.io/donate/"><img src="https://raw.githubusercontent.com/p4inz-code/donate/main/qr.svg" alt="UPI QR code. Scan it with any UPI app." width="200"></a>

`9321614988@jio`

On your phone? [Open the donation page](https://p4inz-code.github.io/donate/).

Outside India, or prefer a card?

<a href="https://buymeacoffee.com/p4inz"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-p4inz-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a>

</div>
<!-- SUPPORT-BLOCK:END -->

## More from P4INZ

- [Kanvaz](https://atharvapatil.tech/kanvaz/): Your references, connected.
- [BeamDrop](https://atharvapatil.tech/beamdrop/): Send files to your phone over your own Wi-Fi.
- [MINK](https://atharvapatil.tech/projects/mink/): A programming language that compiles to one native Windows .exe.
- [Project Ascent](https://atharvapatil.tech/ascent/): A climber, a rotten tower, and levels that re-roll every time you die.
- [Painz Browser](https://atharvapatil.tech/painz-browser/): A browser that keeps quiet.

All projects are on [atharvapatil.tech/work](https://atharvapatil.tech/work/), the portfolio is [atharvapatil.tech](https://atharvapatil.tech/), the code is at [github.com/p4inz-code](https://github.com/p4inz-code) and email is [atharva.patil.cg@gmail.com](mailto:atharva.patil.cg@gmail.com).
