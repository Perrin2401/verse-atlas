<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Perrin2401/verse-atlas"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Perrin2401/verse-atlas/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Perrin2401/verse-atlas/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Perrin2401/verse-atlas star, fork and clone history" src="https://opensourceads.com/api/widget/Perrin2401/verse-atlas/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Perrin2401/verse-atlas"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Perrin2401/verse-atlas/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Perrin2401/verse-atlas/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Perrin2401/verse-atlas sponsor" src="https://opensourceads.com/api/widget/Perrin2401/verse-atlas/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Perrin2401/verse-atlas/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Perrin2401/verse-atlas/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Perrin2401/verse-atlas/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">Verse Atlas</h1>

<p align="center">A browser-based studio for procedural 2D avatars, and the engine that animates them.</p>

<p align="center">
  <a href="https://github.com/Perrin2401/verse-atlas/stargazers"><img src="https://img.shields.io/github/stars/Perrin2401/verse-atlas?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/Perrin2401/verse-atlas/commits"><img src="https://img.shields.io/github/last-commit/Perrin2401/verse-atlas" alt="Last commit"></a>
  <a href="https://github.com/Perrin2401/verse-atlas/issues"><img src="https://img.shields.io/github/issues/Perrin2401/verse-atlas" alt="Open issues"></a>
  <a href="https://github.com/Perrin2401/verse-atlas"><img src="https://img.shields.io/github/languages/top/Perrin2401/verse-atlas" alt="Top language"></a>
</p>

Verse Atlas is a mirror of the `smontlouis/bible-strong-avatar-lab` project. It combines
3D-inspired geometry with SVG rendering: you build a character, watch it play a shared catalogue
of states, clips, faces and gestures, and export it for your own product. The application runs
entirely in the browser, and the avatar library is stored locally.

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [The character and the catalogue](#the-character-and-the-catalogue)
- [Export](#export)
- [Project structure](#project-structure)
- [Development](#development)
- [Production build](#production-build)
- [Technical overview](#technical-overview)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

The Studio lets you create a 2D character from a body built out of a primary surface and extra
3D-inspired parts, then animate it. Each character plays the same catalogue of states (`idle`,
`thinking`, `searching`, `happy` and others), which draw clips, hand over to the next state, and
can be overlaid with faces and gestures. The result can be exported as a file, rendered in your
own app through a runtime package, or saved as a picture.

## Features

| Area            | What you get                                                                                    |
| --------------- | ----------------------------------------------------------------------------------------------- |
| Library         | Create, rename, duplicate, delete and import avatars; saved in browser local storage.           |
| Body            | A primary surface plus additional parts, each with its own colour; parts can follow the head.  |
| Face            | Colours, outline, nose, mouth, eye size, gap and height, and the perspective of the face.       |
| Pose            | Pose the avatar by hand, by dragging it on the stage or in the Pose tab.                        |
| States          | Play any state of the catalogue and choose whether it hands over to the next one.               |
| Clips           | Explore each clip on a timeline: its tracks, keys, easings and curves.                          |
| Overlays        | Hold a face and lay gestures (`nod`, `bounce`, `spin`) over whatever plays.                     |
| Photo Mode      | Export SVG or PNG pictures with transparent, solid, linear-gradient or radial-gradient backgrounds. |
| Languages       | English, French and Simplified Chinese.                                                         |
| Export          | Character files as `.avatar.json`, with integration instructions for React, React Native or JavaScript. |

## Quick start

### Requirements

- Node.js 22.12 or newer (see `.nvmrc`)
- pnpm 10.34 (declared by the `packageManager` field in `package.json`)

### Install and run

```bash
pnpm install
pnpm dev
```

Then open `localhost:5173` in your browser.

## Usage

The stage is on the left and the inspector is on the right, with a player at the bottom that shows
what is playing and which face and gestures are laid over it. The inspector has five tabs:

1. **Avatars**: pick, create, duplicate, import or delete an avatar, and build its body, colours and face.
2. **Pose**: place the avatar by hand. Letting go joins back to the clip where it was waiting.
3. **States**: play a state, see the clips it draws and the rule that selects them, and choose whether it hands over.
4. **Clips**: play one clip alone and read it on its timeline.
5. **Export**: download the character, copy integration instructions, or open Photo Mode.

Avatars of the first version of the file format keep only their character; their expressions and
animations are not read.

## The character and the catalogue

A character is what an avatar is, apart from what it does: its body, colours, outline, nose,
mouth, eye build and perspective. Every character plays the same catalogue: about fifty states,
the clips they draw, nine faces, three gestures and thirteen spinner patterns. The vocabulary is
defined in [CONTEXT.md](./CONTEXT.md).

## Export

### Character file

**Export** downloads the character as `<name>.avatar.json`. The runtime renderers read this file.

### Runtime packages

Four npm packages render a character. Choose by target:

| Target                        | Package                                                                          |
| ----------------------------- | -------------------------------------------------------------------------------- |
| React DOM, React Native Web   | [`@bible-strong/avatar-react`](./packages/avatar-react/README.md)                |
| React Native (iOS, Android)   | [`@bible-strong/avatar-react-native`](./packages/avatar-react-native/README.md)  |
| Browser without React         | [`@bible-strong/avatar-web`](./packages/avatar-web/README.md)                    |
| Custom renderer, or tests     | [`@bible-strong/avatar-core`](./packages/avatar-core/README.md)                  |

The three renderers depend on `avatar-core` and share one vocabulary: `createAvatar` for a file
known at build time, then `state`, `lookAt`, `muted`, `settleAfterMs` and gestures.

For SwiftUI on iOS and macOS, use [AvatarSwift](./packages/avatar-swift/README.md), installed with
Swift Package Manager from this repository. It reads the same character files and plays the same
catalogue.

Working examples are in [`examples/`](./examples): a React and Vite consumer, a plain web and Vite
consumer, and a Swift demo.

### Photo Mode

Photo Mode exports the avatar on the stage as SVG or PNG. You can choose the resolution and the
background.

## Project structure

| Path                    | Responsibility                                                          |
| ----------------------- | ----------------------------------------------------------------------- |
| `src/app/`              | Application shell and global styles.                                    |
| `src/features/editor/`  | The Studio: stage, inspector tabs, clip and state editors, export.     |
| `src/components/ui/`    | Reusable interface components.                                          |
| `src/agentDocs/`        | Plain-text documentation pages served for coding agents.                |
| `src/i18n/`             | Interface translations.                                                 |
| `packages/avatar-core/` | Geometry, catalogue, engine and file reading, framework-independent.    |
| `packages/avatar-react/`, `avatar-react-native/`, `avatar-web/` | Runtime renderers.           |
| `packages/avatar-swift/`| SwiftUI and Metal renderer, with parity tests against the TypeScript engine. |
| `examples/`             | Consumer applications for each runtime.                                 |
| `public/`               | Static assets and authoring guides (for example [clip-authoring.md](./public/clip-authoring.md)). |
| `docs/`                 | Architecture decisions (ADRs), specs and publishing notes.              |
| `scripts/`              | Node scripts for type checks and package smoke tests.                   |

<details>
<summary>Other top-level files</summary>

- `AGENTS.md`: instructions for coding agents working in this repository.
- `CONTEXT.md`: the shared vocabulary of states, clips, faces and gestures.
- `TIMELOG.md`: development log.
- `legacy/`: earlier standalone HTML prototypes.
- `.changeset/`: release notes configuration for the packages.
- `.github/workflows/`: continuous integration and release workflows.

</details>

## Development

Useful commands:

| Command           | Purpose                                                         |
| ----------------- | --------------------------------------------------------------- |
| `pnpm dev`        | Start Vite in development mode.                                 |
| `pnpm typecheck`  | Run TypeScript in strict, no-emit mode.                         |
| `pnpm test`       | Run the Vitest suite once.                                      |
| `pnpm test:watch` | Run Vitest in watch mode.                                       |
| `pnpm build`      | Create a production build in `dist/`.                           |
| `pnpm preview`    | Serve the production build locally.                             |
| `pnpm format`     | Format the repository with Prettier.                            |
| `pnpm check`      | Run formatting, type checking, tests and the production build.  |

Before opening a pull request, run the full local check:

```bash
pnpm check
```

The GitHub Actions workflow in [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) runs the
same command on every push and pull request.

## Production build

```bash
pnpm build
pnpm preview
```

The site is written to `dist/`. It is a client-only Vite application with no server runtime and no
environment variables. The build uses relative asset paths, so `dist/` can be hosted at a domain
root or a subpath, including a GitHub Pages project URL. Any static host that serves `index.html`
can deploy it.

The React entry point integrates Vercel Web Analytics and Speed Insights. They only collect data
after both products are enabled in the Vercel project dashboard and the project is redeployed.

Publishing the runtime packages is described in [docs/PUBLISHING.md](./docs/PUBLISHING.md).

## Technical overview

- **React 19** coordinates the editor UI and durable application state.
- **TypeScript** in strict mode.
- **Vite 8** for the development server and production build.
- **SVG** renders the avatar geometry. The engine writes frames to it directly, without React renders.
- **Motion** drives the Studio's gizmos and transitions.
- **Tailwind CSS 4** and components under `src/components/ui/` form the interface layer.
- **Vitest** covers geometry, the engine, the renderers, editing, persistence and export.

Geometry, catalogue and engine live in `packages/avatar-core` and do not depend on a framework.
React state stores durable editor data; per-frame changes are drawn without going through React
state.

Architecture decisions are recorded in [docs/adr/](./docs/adr/).

## Contributing

Contributions are welcome through issues and pull requests. A typical workflow:

```bash
git clone https://github.com/Perrin2401/verse-atlas.git
cd verse-atlas
pnpm install
git checkout -b my-change
pnpm check
```

Commit your change on the branch, push it, and open a pull request. Read [AGENTS.md](./AGENTS.md)
for the conventions the project follows.

## License

The packages under `packages/` are published under the MIT license. See the root
[LICENSE](./LICENSE) file and the per-package `LICENSE` files.

## Provenance and credits

Verse Atlas is based on
[smontlouis/bible-strong-avatar-lab](https://github.com/smontlouis/bible-strong-avatar-lab),
a TypeScript project by its original author. The code, catalogue and documentation in this
repository come from that work.

This repository's history has been re-authored under this owner (Perrin2401), so the commit log
here does not reflect the upstream commit history. Please credit the original project when you
reuse or redistribute this code.
