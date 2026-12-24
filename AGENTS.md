# AGENTS.md — the Dynamic Agents gates workspace

The gates half of the system: the foundation a gate is built on, the
adapters that connect a gate to a messaging platform, and the wire contract that
keeps a gate and the agent runtime from drifting apart.

| repo | what it is |
| ---- | ---------- |
| [`g2a-protocol`](g2a-protocol/AGENTS.md) | the gatekeeper↔agent wire contract: constants and pure functions, no dependencies |
| [`gates-core`](gates-core/README.md) | the mandatory foundation: the platform-agnostic gate machinery on Cloudflare Workers. Not started yet: a README and a license |
| [`gates-adapters`](gates-adapters/README.md) | the adapters that connect a gate to a messaging platform, one subpath each. Not started yet, like `gates-core` |
| [`create-dynamicagents`](create-dynamicagents/AGENTS.md) | the CLI behind `npm create dynamicagents`, which scaffolds gates, leaders and agents |

A gate runs exactly one adapter, as an agent runs exactly one harness.
`gates-core` defines the contract an adapter implements and calls it,
`gates-adapters` holds the adapters, and each gate picks one. The **platform** is
Slack or Teams itself, and a **channel** is only ever a place people post there,
never the adapter.

`g2a-protocol` is the one coupling between a gate and an agent, and every
rule in it — no dependencies above all — holds because both sides of every
crossing depend on it. The agent side lives in a separate workspace
([`dev-agents`](https://github.com/dynamicagents/dev-agents): `agents-core`,
`agents-harnesses`, `agents-plugins`). `g2a-protocol` and `create-dynamicagents` are submodules of
both, pinned independently — each workspace records what was green for its own
side, so the two pins may legitimately differ.

The gates built on this side live outside the workspace, and none is
checked out here. Looping AI's own,
[`Looping-AI/slack-gate`](https://github.com/Looping-AI/slack-gate), predates
`gates-core`: it is built on `g2a-protocol` directly and hosts its built-in
agents on `@dynamicagents/agents-core`. Its own `AGENTS.md` says what that ties it
to.

---

## Where a change goes

| You are changing… | It goes in |
| ----------------- | ---------- |
| a value both sides must spell identically | `g2a-protocol` |
| anything that signs, verifies, fetches, or reads config | the consumer, never the protocol |
| what every gate does the same way, whatever its platform | `gates-core` |
| an adapter, the same for every gate that runs it | `gates-adapters` |
| which adapter one gate runs, its routing or registration | that gate's own repository |
| the agent runtime's half of verification | `agents-core`, in the other workspace |
| what `npm create dynamicagents` asks, or writes into a new project | `create-dynamicagents` |
| a developer skill, or a script both workspaces run | [`dev-skills`](https://github.com/dynamicagents/dev-skills), then a skills update here |
| how a published package releases: its guards, the publish, the tag | [`devkit`](https://github.com/dynamicagents/devkit) (`.github/workflows/npm-release.yml`), which each package's `release.yml` calls |
| whether a change is a patch or a minor | the `releases` skill, from `dev-skills` |

The test for `g2a-protocol` is two questions, and both must point that way: **must two
repos spell it identically**, and **can they both import it from somewhere that already
owns it?** If the second is yes, it belongs there and not here.

The card and endpoint checks stay in the gatekeeper; the verification chain stays in
agents-core. They are not the same check and must not be made to look like one.

---

## A changed value in `g2a-protocol` is a change to the wire

The two sides do not interoperate across it in either direction — a mismatched claim
name is a total outage, not a degraded mode. So:

- **A changed value is a minor**, with `npm version minor`. On 0.x, npm reads `^0.1.0`
  as `0.1.x`, so a minor is a hard break nobody picks up by accident: someone has to
  type the new range and notice why. Renaming a constant whose string stays the same is
  a patch, since the build names it and nothing on the wire moves; the `releases` skill
  has the line between the two.
- **Ship a changed value to both consumers in the same release.** There is no ordering
  where one goes first safely. A rename that keeps its string ships to each on its own
  schedule, since both sides still speak the same wire.
- **Update `src/claims.spec.ts` by hand.** Those assertions are literals, not references,
  deliberately — importing a constant and asserting it equals itself tests nothing.
  Typing the string twice is the point; the second time is when the cost registers.

A version bump reaching `main` is what ships it: on the first green Test run for a commit
carrying that version, `release.yml` publishes over OIDC and only then cuts the tag.

---

## Working here

```bash
npm run bootstrap    # submodules on a branch, node_modules, skill links. Run this first.
npm run check        # skill links and submodule structure are intact
npm run skills       # re-link .claude/skills after adding or removing a skill
npm run sync         # put every submodule on its branch and fast-forward it
```

**How this workspace works is the `superproject` skill**, and so are the scripts these
commands run (`.agents/skills/superproject/scripts/`). Load it before cloning, syncing,
editing `.gitmodules` or committing a gitlink. In short: `bootstrap` and `sync` leave every
submodule on the branch `.gitmodules` declares, `main` for each, and never on a detached
HEAD; every submodule url is HTTPS, and SSH is a global `insteadOf` of your own; a
submodule pointer is a known-good combination, and a PR whose only change is a gitlink is
never opened unprompted. The skill has the why of each.

**Verify with `npm run check` in the repo you touched, not `npm test`.** Vitest
transpiles specs without typechecking them, so a type error passes a green suite.

---

## Pull requests

**Before opening, answering or merging a PR in any of these repos, load the
`pull-requests` skill.** It holds the rules and the scripts: one Copilot review per PR,
requested when it opens ready for review, answered in one pass with every thread replied
to and resolved; never another review asked for, and never one waited for; and a merge
only once the review has landed, because merging does not cancel one in progress.

---

## Skills

Skills live in `.agents/skills/`, and `.claude/skills/` holds a relative link to each,
which is where Claude Code looks. Both are committed, so a clone carries its skills, and
`skills-lock.json` records where each installed skill came from:

- **`superproject`, `pull-requests`, `releases` and `cloudflare-inspect`** are authored in
  [`dynamicagents/dev-skills`](https://github.com/dynamicagents/dev-skills), which
  `dev-agents` installs from too. Change one there, never here: the next update overwrites
  this copy.
- **The platform skills** come from Cloudflare's and Vercel's own repositories.

**The Cloudflare skills are the reference for the platform: use them instead of recalling
it.** `cloudflare`, `wrangler`, `workers-best-practices`, `durable-objects` and `agents-sdk`
retrieve current documentation rather than relying on training data, which for Workers APIs
and limits goes stale fast. Reach for them before answering from memory about bindings,
limits, compatibility dates, or Durable Object and Workflow rules. Neither this file nor a
repo's own `AGENTS.md` should grow a third copy of what they already say.

Adding, removing and updating a skill, and why the install names two agents, are the
`superproject` skill's, under its section on the skills a workspace installs. A dependency
round updates them: `npx skills check`, then `npx skills update -p -y`, with the updated
copies and `skills-lock.json` in the round's PR. `npm run check` fails on a skill with no
link, because Claude Code does not announce a skill it never found.

---

## Running Claude here

Launch from this directory. Skill discovery walks parent directories only as far as the
repository root, and each submodule is its own repository root — so a session started
inside `g2a-protocol/` may not see the workspace skills, while one started here sees
both these and, on demand, each repo's own `AGENTS.md` as you work in it.
