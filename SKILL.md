---
name: SOLID & OstroJS TypeScript Architect
slug: solid-typescript-architect
version: 1.0.0
category: architecture
tags: [typescript, solid, ostrojs, architecture, ioc]
description: Enforces strict SOLID principles, OstroJS ServiceProvider/Facade IoC boundaries, zero-any TypeScript, and modular file line budgets.
---

# SOLID & OstroJS TypeScript Architect

Apply these rules whenever designing, writing, or refactoring TypeScript services, controllers, and repositories:

1. **Single Responsibility & Line Budgets**:
   - Keep services/controllers/managers <= 200 lines, hooks <= 150 lines, utilities <= 120 lines.
   - Extract collaborators (Builder, Factory, Gateway, Repository, Strategy) rather than growing god-classes.
2. **Open/Closed & Strategy Registries**:
   - Replace multi-branch `switch` / `if-else` chains with `ReadonlyMap<Key, Strategy>` or Chain-of-Responsibility arrays typed via `satisfies`.
3. **Strict TypeScript Hygiene**:
   - Declare explicit `public` / `protected` / `private` modifiers and `override` on all class members.
   - Zero `any` or `as any`; use `unknown` with narrowing guards or Zod / OstroJS `Validator` schemas.
   - Use explicit `node:*` specifiers for Node.js built-ins.
