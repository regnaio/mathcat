# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Package manager is pnpm; this is a pnpm workspace (root + `docs` + `examples`).

- `pnpm build` — clean `dist/` and run Rollup. Produces ES modules and `.d.ts`.
- `pnpm test` — Vitest. **The test files import from `../dist`, so `pnpm build` must be run first** (and re-run after any `src/` change you want to test). Run a single test file with `pnpm test tst/vec3.test.ts`, or filter by name with `pnpm test -t 'slerp'`.
- `pnpm lint` / `pnpm format` — Biome, with `--write` (auto-fixes). Config: 4-space indent, single quotes, line width 130.
- `pnpm docs` — regenerate the top-level `README.md` from `docs/README.template.md`. See "Docs generation" below.
- `pnpm --filter mathcat-examples dev` — run the Vite example app (`examples/`).

## Architecture

### Module layout and public API shape

Every math domain lives in its own file under `src/` (`vec3.ts`, `quat.ts`, `mat4.ts`, `box3.ts`, …) and is re-exported from [src/index.ts](src/index.ts) as a **namespace**:

```ts
export * as vec3 from './vec3';
export * as quat from './quat';
```

Consumers call `vec3.add(out, a, b)`, `quat.slerp(...)`, etc. A handful of modules (`quickhull2`, `quickhull3`, `circumcircle`, `noise`, `random`, `common`) are re-exported flat with `export *`. All shared types live in [src/types.ts](src/types.ts) and are re-exported at the root.

### Data representation: plain arrays, no classes

Types are tuple arrays or minimal plain objects — **never classes, never typed arrays**:

- `Vec3 = [x, y, z]`, `Quat = [x, y, z, w]`, `Mat4 = [e1..e16]`, `Box3 = [minX, minY, minZ, maxX, maxY, maxZ]` (flat, not nested).
- Object-shaped types only when they carry named semantic fields: `Plane3 = { normal, constant }`, `Sphere = { center, radius }`, `OBB3 = { center, halfExtents, rotation }`, `Raycast3 = { origin, direction, length }`.

This keeps everything JSON-serializable and is a deliberate design constraint — do not introduce classes or `Float32Array` buffers.

### Out-parameter calling convention

The vec/quat/mat/box/etc. APIs follow the glMatrix convention: the **first argument is the output**, which is mutated in place and also returned.

```ts
export function add(out: Vec3, a: Vec3, b: Vec3): Vec3 { … }
```

`create()` / `clone()` / `fromValues()` are the allocating entry points; everything else should be allocation-free and reuse `out`. When a function needs scratch space, allocate a module-level temp via an IIFE and tag it `/*@__PURE__*/` so it tree-shakes (see existing patterns in `mat4.ts`, `obb3.ts`).

### Tree-shaking is load-bearing

Several build/config choices exist specifically to keep per-function tree-shaking working — don't undo them without understanding the consequence:

- `package.json` has `"sideEffects": false` and `"type": "module"`.
- `rollup.config.mjs` uses `preserveModules: true` with `preserveModulesRoot: 'src'`, so `vec3.add` and `quat.multiply` can be individually dropped by consumers' bundlers.
- TypeScript declarations are emitted by the Rollup TS plugin with `emitDeclarationOnly: true`; Rollup handles the JS output.
- IIFEs and scratch-variable allocations must carry `/*@__PURE__*/` annotations.

The `src/index.ts` file has `/** biome-ignore-all assist/source/organizeImports: ordering */` at the top because export order is intentional; don't reorder.

### Docs generation

`README.md` at the repo root is **generated** — edit [docs/README.template.md](docs/README.template.md) instead, then run `pnpm docs`. The generator ([docs/build.js](docs/build.js)) uses the TypeScript compiler API to walk `src/`, discover exported functions/types per namespace, and expand these template tags:

- `<RenderAPI />` — full API table-of-contents + per-function signatures with JSDoc.
- `<RenderType type="import('mathcat').TypeName" />` — printed type alias.
- `<RenderSource type="import('mathcat').TypeName" />` — raw source of a symbol.
- `<Snippet source="./path.ts" select="name" />` — extracts code between `/* SNIPPET_START: name */` and `/* SNIPPET_END: name */` markers.

Because docs are driven by the AST, well-formed JSDoc on exported functions flows into the README automatically.

### Testing notes

Tests import the **built** output (`from '../dist'`), not `../src`, so they exercise the shipped bundle. This is why `pnpm build` is a prerequisite and why changes to source code aren't visible to tests until you rebuild.

### Provenance

The `vec*`, `quat*`, `mat*` modules originated as a TypeScript port of [glMatrix](https://glmatrix.net/) but have diverged — don't assume upstream parity. Simplex noise is adapted from pmndrs/maath (via josephg/noisejs).
