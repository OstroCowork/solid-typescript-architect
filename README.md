# SOLID & OstroJS TypeScript Architect (`solid-typescript-architect`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-skills-7c3aed.svg)](https://marketplace.ostrojs.com/skills/solid-typescript-architect)
[![Category](https://img.shields.io/badge/Category-architecture-f59e0b.svg)](https://marketplace.ostrojs.com/skills/solid-typescript-architect)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/skills/solid-typescript-architect)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fskills-1f2937.svg)](https://github.com/OstroCowork/solid-typescript-architect)

Enforces strict SOLID principles, OstroJS `ServiceProvider`/`Facade` IoC boundaries, zero-`any` TypeScript, and modular file line budgets.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`ostro.manifest.json`](./ostro.manifest.json) | Canonical skill package manifest, governance metadata, and repository links |
| [`SKILL.md`](./SKILL.md) | Primary skill instructions, frontmatter metadata, and SOLID TypeScript architecture rules |
| [`references/solid-checklist.md`](./references/solid-checklist.md) | Pre-merge SOLID and TypeScript hygiene checklist |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Scope & Activation

- **Extension Type:** `skills`
- **Category:** `architecture`
- **Publisher Tier:** `official_default`
- **Audience:** `agent_callable`
- **Removable:** `true`
- **Activation Tags:** `typescript`, `solid`, `ostrojs`, `architecture`, `ioc`

---

## Core Rules & Checklists (`SKILL.md`)

Apply these rules whenever designing, writing, or refactoring TypeScript services, controllers, and repositories:

1. **Single Responsibility & Line Budgets**
   - Keep services, controllers, and managers `<= 200` lines, hooks `<= 150` lines, and utilities `<= 120` lines.
   - Extract collaborators (Builder, Factory, Gateway, Repository, Strategy) rather than growing god-classes.
2. **Open/Closed & Strategy Registries**
   - Replace multi-branch `switch` / `if-else` chains with `ReadonlyMap<Key, Strategy>` or Chain-of-Responsibility arrays typed via `satisfies`.
3. **Strict TypeScript Hygiene**
   - Declare explicit `public` / `protected` / `private` modifiers and `override` on all class members.
   - Zero `any` or `as any`; use `unknown` with narrowing guards or Zod / OstroJS `Validator` schemas.
   - Use explicit `node:*` specifiers for Node.js built-ins.

---

## Included References (`references/`)

- **[`references/solid-checklist.md`](./references/solid-checklist.md)** — *SOLID Pre-Merge Checklist*:
  - Zero `any` / `as any`
  - Explicit visibility & `override`
  - Collaborators injected via constructor or Facade
  - All files within line budgets

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/skills/solid-typescript-architect](https://marketplace.ostrojs.com/skills/solid-typescript-architect)
- **Repository:** [https://github.com/OstroCowork/solid-typescript-architect](https://github.com/OstroCowork/solid-typescript-architect)
- **Issues:** [https://github.com/OstroCowork/solid-typescript-architect/issues](https://github.com/OstroCowork/solid-typescript-architect/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
