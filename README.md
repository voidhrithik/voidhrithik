# Hrithik Prasad

Technical Lead at [Roboto Studio](https://github.com/robotostudio). I build full stack products and own the parts that are actually hard: multi-tenant data, job orchestration, LLM pipelines, and the architecture that keeps it from breaking.

[hrithik.dev](https://hrithik.dev) · [hello@hrithik.dev](mailto:hello@hrithik.dev) · Bangalore, IST

---

## Shipped upstream

Fixes merged into projects I don't own. The pattern, such as it is: try the fix the issue suggests, find out why it's wrong, ship the smaller one that isn't.

**[Shelve](https://github.com/HugoRCD/shelve)** · 451★

At a monorepo root, `pull` had no project of its own, so it fell back to the workspace name, created that project, pulled nothing into it, and reported success. I rewrote `push`, `pull`, `diff` and `sync` to run once per package. Three more bugs turned up on the way: root config was half-ignored, `autoCreateProject: false` was overridden by `--yes` (I made four junk projects on a live team before I spotted it), and thrown CLI errors never reached the JSON envelope. Shipped in v5.1.0, and Hugo [credited me by name in the release post](https://x.com/hugorcd/status/2089769973547987226).
&nbsp;&nbsp;→ [#766](https://github.com/HugoRCD/shelve/pull/766) · [#765](https://github.com/HugoRCD/shelve/pull/765)

**[Portable Text Editor](https://github.com/portabletext/editor)** · 269★

A Behavior that matched but returned no actions still let the native event fire. I tried the fix the issue proposed first: it closes the reported case and breaks `forward`, because once the loop has exited, false-because-forward and false-because-nothing-ran are the same value. The real fix claims the event the moment the guard matches, which is one line. I flagged the one behaviour change it introduces, an action set that throws now prevents where main didn't, as a judgement call rather than leaving the maintainer to find it.
&nbsp;&nbsp;→ [#3027](https://github.com/portabletext/editor/pull/3027)

**[Sanity Visual Editing](https://github.com/sanity-io/visual-editing)** · 62★

Reordering an array item threw whenever its `_key` came out all digits. The encode side writes an index and a `_key` identically, so `urlStringToPath` has to break the tie, and its index regex matched any run of digits and got tested first. Bounding that quantifier to nine digits sends anything longer down the key branch, which covers every 12-character `randomKey`. A short hand-authored key stays ambiguous, and no magnitude rule fixes it, so I said so instead of implying the fix was total.
&nbsp;&nbsp;→ [#3564](https://github.com/sanity-io/visual-editing/pull/3564)

---

## Maintain

**[turbo-start-sanity](https://github.com/robotostudio/turbo-start-sanity)** · 172★ · 58 forks

Active maintainer of this Next.js and Sanity monorepo template. I wrote the CI, the Playwright E2E suite, and the ReDoS fix in slug handling.

**[turbo-start-bigcommerce](https://github.com/robotostudio/turbo-start-bigcommerce)**

Next.js 16 + Sanity + BigCommerce starter, most of it mine. The work I'd point at is the failure modes: ten paths where a failed read rendered as a healthy page saying something untrue, a cart write refused from a tab that had fallen behind, checkout unwedged from a `settle()` that was waiting on a read which writes nothing, and a revalidation endpoint that would otherwise have served build-time content forever.

---

## Working with

TypeScript · Node · Hono · tRPC · Drizzle · Postgres · Trigger.dev · Next.js · React Server Components · TurboRepo · Sanity

Currently reading *Designing Data-Intensive Applications*, and learning Go.
