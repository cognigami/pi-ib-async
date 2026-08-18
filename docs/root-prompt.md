You are working in `pi-ib-async`, a new git/JJ repository for a Pi skill about `ib-async`.

Goal: design, plan, and implement an initial wrapper-specific Pi skill that helps agents work with projects using `[WRAPPER_NAME]`, while relying on the root `ibkr-tws-api` skill for canonical Interactive Brokers TWS API semantics.

Important local paths:

- Root skill repository: `../pi-ibkr-tws-api`
- Root design docs:
  - `../pi-ibkr-tws-api/docs/skill-collection-design.md`
  - `../pi-ibkr-tws-api/docs/ibkr-tws-api-skill-design.md`
  - `../pi-ibkr-tws-api/docs/ibkr-tws-api-implementation-plan.md`
- Root skill scaffold: `../pi-ibkr-tws-api/skills/ibkr-tws-api/`
- Wrapper source checkout: `~/Documents/ib_async/`

Version-control rules:

- Use `vc_*` tools for JJ inspection/description/commit workflows.
- Start by inspecting the current JJ state.
- Give the current change a useful description before editing.
- Do not use raw `git`/`jj` commands unless the harness explicitly requires it.

Research constraints:

- Do not read the entire IBKR official documentation.
- Prefer the root skill docs for canonical taxonomy and safety boundaries.
- If a `pi-web-access` or similar web browsing/search extension is available, use it only for targeted official IBKR page discovery and verification; do not bulk scrape or mirror docs.
- Use plain `fetch_url` only when the exact official URL is already known and a single-page check is enough.
- Inspect the wrapper source checkout enough to understand package idioms, examples, and API shape.
- Use targeted searches/reads rather than broad dumping.

Deliverables:

1. Create repository docs:

   ```text
   docs/
     pi-ib-async-skill-design.md
     pi-ib-async-implementation-plan.md
   ```

2. Create initial skill scaffold:

   ```text
   skills/ib-async/
     SKILL.md
     references/
       map.md
       setup-and-client.md
       contracts.md
       market-data.md
       historical-data.md
       orders.md
       account-portfolio.md
       executions-commissions.md
       errors-and-pacing.md
     examples/
       basic-connection.md
       market-data.md
       historical-data.md
       order-lifecycle.md
   ```

3. Keep reference files concise. They should be wrapper navigation cards, not comprehensive manuals.

Design requirements:

- The wrapper skill must instruct agents to load `ibkr-tws-api` for canonical TWS API semantics.
- The wrapper skill should explain how `[WRAPPER_NAME]` maps onto core TWS API ideas: client, wrapper/callbacks/events, request IDs, contracts, orders, trades/fills, account state, errors, and pacing.
- The skill should capture wrapper-specific idioms, naming conventions, async/concurrency model, lifecycle patterns, and common gotchas.
- Live order placement/modification/cancellation must reference the root skill safety guidance.
- Avoid copying large source or documentation excerpts.

Suggested workflow:

1. Read the root collection and root skill design docs.
2. Inspect the wrapper package README, examples, docs, and public API surface.
3. Draft the wrapper skill design doc.
4. Draft the wrapper implementation plan.
5. Implement the initial skill scaffold.
6. Ensure `SKILL.md` has valid Pi skill frontmatter:

   ```yaml
   ---
   name: ib-async
   description: ...
   ---
   ```

7. Inspect changed files through `vc_inspect` and summarize what was created.

Wrapper-specific hints:

- Pay attention to `IB`, async helpers, event objects, `Contract`, `Ticker`, `Trade`, order helpers, qualification helpers, and recipes/examples.
