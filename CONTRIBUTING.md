# Contributing to PixelFlow

Thank you for your interest in contributing to PixelFlow! This guide explains how the repository is organized, how to build it locally, and how to submit changes.

## Repository Architecture

PixelFlow uses **npm workspaces** to manage four packages in a single monorepo. Each package is published separately on npm under the `@jpmergulhao` scope.

- **`packages/client`** (`@jpmergulhao/pixelflow-client`) initializes browser tracking scripts and sends client-side events. It includes a Next.js initializer and uses `tsup` to produce ESM and CommonJS bundles.
- **`packages/react`** (`@jpmergulhao/pixelflow-react`) provides `PixelFlowProvider` and the `usePixelFlow` hook. These bindings let React components share consent settings and the list of active platforms across tracking calls.
- **`packages/server`** (`@jpmergulhao/pixelflow-server`) handles server-side event delivery to conversion APIs and hashes user identifiers where required. It uses `tsup` to bundle the server code.
- **`packages/types`** (`@jpmergulhao/pixelflow-types`) defines the TypeScript contracts shared across the other packages. It uses `tsc` with `emitDeclarationOnly` to generate `.d.ts` files without emitting JavaScript.

## Local Environment Setup

1. **Clone the repository.**

   ```bash
   git clone https://github.com/jpedromergulhao/pixelFlow.git
   cd pixelFlow
   ```

2. **Install dependencies from the repository root.**

   Run the following command once at the root so npm can install dependencies and link the workspaces. Do not run it separately inside each package directory.

   ```bash
   npm install
   ```

3. **Build the project.**

   From the repository root, run the workspace build scripts for all four packages.

   ```bash
   npm run build
   ```

## Commit Convention

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification to keep the project history easy to navigate.

Use the format `<type>(<scope>): <subject>`. The scope is optional.

**Allowed types**

- `feat`: Add a feature, such as a new tracking event.
- `fix`: Correct a bug, such as a payload mapping error.
- `docs`: Update documentation only.
- `style`: Change formatting without affecting code behavior.
- `refactor`: Restructure code without adding a feature or fixing a bug.
- `test`: Add or correct tests.
- `chore`: Update build tooling, dependencies, or repository metadata.

**Examples**

- `feat(client): add trackRemoveFromCart event`
- `fix(types): enforce Currency type on BaseCommerceEvent`
- `docs: update setup instructions in README`

## Pull Request (PR) Guidelines

- Create a branch from `main` using the format `feature/feature-name`, `fix/bug-name`, or `docs/doc-name`.
- Keep each pull request focused. When adding a tracking platform, include its shared types in `packages/types` and its implementation in `packages/client`, `packages/server`, or both. Update `packages/react` in the same PR if the React bindings need to change.
- Run `npm run build` from the repository root before pushing and resolve any type or compilation errors.
