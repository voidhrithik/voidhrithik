# Hrithik Prasad

Technical Lead at [Roboto Studio](https://github.com/robotostudio). I build full stack products and own the parts that are actually hard: multi-tenant data, job orchestration, LLM pipelines, and the architecture that keeps it from breaking.

[hrithik.dev](https://hrithik.dev) · [hello@hrithik.dev](mailto:hello@hrithik.dev) · Bangalore, IST

---

## Shipped upstream

Fixes merged into projects I don't own.

**[Shelve](https://github.com/HugoRCD/shelve)** · 451★

`push`, `pull`, `diff` and `sync` only ever touched the repo root. I rewrote them to walk every package in a monorepo: a new workspace resolver, all four commands reworked, six test files, and the docs to match. Both landed in v5.1.0, and Hugo [credited me by name in the release post](https://x.com/hugorcd/status/2089769973547987226).
&nbsp;&nbsp;→ [#766](https://github.com/HugoRCD/shelve/pull/766) · [#765](https://github.com/HugoRCD/shelve/pull/765)

**[Portable Text Editor](https://github.com/portabletext/editor)** · 269★

A Behavior that matched but returned no actions was still letting the native event fire. The fix was one line. The regression test I wrote to prove it was 113.
&nbsp;&nbsp;→ [#3027](https://github.com/portabletext/editor/pull/3027)

**[Sanity Visual Editing](https://github.com/sanity-io/visual-editing)** · 62★

Drag-and-drop reorder threw on any array item whose `_key` came out all digits, because the Content Source Map decoder read it as an array index instead of a key. It hits about half a percent of generated keys, so it looked random.
&nbsp;&nbsp;→ [#3564](https://github.com/sanity-io/visual-editing/pull/3564)

---

## Maintain

**[turbo-start-sanity](https://github.com/robotostudio/turbo-start-sanity)** · 172★ · 58 forks

Production Next.js and Sanity monorepo template. I wrote the CI, the Playwright E2E suite, and the ReDoS fix in slug handling. 67 of its merged PRs are mine.

**[turbo-start-bigcommerce](https://github.com/robotostudio/turbo-start-bigcommerce)**

Next.js 16 + Sanity + BigCommerce starter. Most of the work turned out to be failure modes rather than features: a failed catalog read rendering as an empty page, carts accepting writes from tabs that had gone stale, an unauthenticated cache-purge endpoint.

---

## Working with

TypeScript · Node · Hono · tRPC · Drizzle · Postgres · Trigger.dev · Next.js · React Server Components · TurboRepo · Sanity

Currently reading *Designing Data-Intensive Applications*, and learning Go.
