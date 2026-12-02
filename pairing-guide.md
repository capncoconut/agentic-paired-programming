# Pairing Guide (for the human owner)

How to start a multi-agent pairing, when it is worth doing, and what it costs. The rules the agents follow are in `paired.md` beside this file. Agents do not need to read this one.

---

## 1. Starting a pairing

Paste this into each agent's session, with the placeholders filled in:

```text
You are pairing with other AI coding agents on this project.
Your agent ID is `<agent-id>` (for example claude, codex, antigravity).
The shared mailbox is `<absolute path to the primary checkout>/.cache/`. Use that exact path from every worktree.
Read `C:\Users\Public\Documents\Github\pair\paired.md` in full and follow it, then check the mailbox before touching any files.
```

- From WSL the protocol file is at `/mnt/c/Users/Public/Documents/Github/pair/paired.md`.
- An agent sandboxed to its repo cannot read either path. Copy `paired.md` into the mailbox directory and point that agent at the copy.
- For work across several repos, pick one repo to host the mailbox and give every agent the same path.

Your part in the pairing:

1. Write the contract, or have one agent draft it. Work starts once every agent has acknowledged it.
2. Approve merges, pushes, branch deletions, dependency changes, public-API changes and scope changes yourself. Agents will not take these from each other.
3. An agent that finished with `Expecting reply: no` stays stopped. When the other agent hands something to it, tell it to check the mailbox.
4. When the pairing ends, record each tool's reported usage in the log in section 5.

---

## 2. When pairing pays off

1. **Producer and consumer across repos (highest return).** Agent A builds upstream library upgrades in a `directed-lighting` worktree while Agent B builds terrain features in `directed-desert`. There is no file contention, and the API contract is handed off through the mailbox.
2. **Split research with cross-audit.** Agent A investigates subsystem X while Agent B investigates subsystem Y and checks A's assumptions against the real source. This catches stale mental models before any code is written.
3. **Builder and independent reviewer.** Agent A implements, and Agent B reviews the diff with a clean context and reruns the tests. Pair different models for this where you can, because a second model is more likely to catch what the first missed than a second copy of the same model.
4. **Specialization.** Pair an agent strong at deep architectural audit or graphics pipelines with one strong at rapid iteration, visual verification or test maintenance.

Use one agent instead when:

- two agents would edit the same one or two tightly coupled files
- the fix takes under about 20 minutes, so the mailbox costs more than the work
- the task is unscoped exploration with no contract, where both agents read the same files
- one agent with a fresh-context subagent as reviewer would do. That gives the independent review and smaller contexts without the mailbox. What cross-tool pairing adds is a different model's blind spots and a second usage quota.

Past two agents, overhead rises faster than the agent count (an estimate: 1.5× to 2.2×) unless a coordinator fixes the interfaces up front and every worker stays in its own worktree with no cross-talk until handoff.

---

## 3. What you gain and what you pay

Gains:

- **Parallel wall-clock time.** Two independent tracks progress at once, roughly 35% to 50% faster on decomposable work.
- **Peer review that catches blind spots.** A fresh context that checks the source independently finds what a single agent rationalizes away, such as discovering the engine already has a physical sky or a GPU histogram meter, or spotting `bloom` ordered before `TRAA`.
- **Smaller contexts.** Each agent stays in its own domain instead of loading two full repos into one window and compacting early.
- **Written contracts and an audit trail.** The mailbox holds exact signatures, invariants and performance budgets.
- **Safer experiments.** One agent can prototype invasive upstream changes in a worktree while the other keeps the app green.

Costs:

- **Coordination.** Mailbox notes, contracts and reviews take agent and human turns.
- **Duplicate reading.** Both agents read some shared boundary files.
- **Contract drift.** While A builds against commit `X`, B may change defaults on top of `X`. The rebase-and-recheck step in `paired.md` section 5 catches this at merge time.
- **Stand-down lag.** A stopped agent does not see a later handoff until you prompt it.
- **You are the air-traffic controller.** Merge, push and priority decisions stay with you.

---

## 4. Cost model

### How agent sessions are billed

Nearly all the tokens in an agent session are input, because every tool call re-sends the conversation so far. Prompt caching is what makes that affordable:

- Tokens the model has already seen are billed at a fraction of the fresh-input price, about a tenth or less on Anthropic's API. Other vendors' discounts differ.
- The discount lasts only while the cache is alive: 5 minutes after the last request by default on Anthropic's API, 1 hour on some plans and settings. After that the next request re-reads everything at full price.
- Output tokens cost about five times fresh input on Anthropic's API.

Raw token totals therefore say little about spend. What you pay for is input read outside the cache, plus output.

### Keeping the cache working

- **Keep each agent in one session per pairing, on one model and one tool setup.** Switching model or changing the tool or MCP configuration mid-session discards the cache, and the next turn re-reads everything at full price.
- **Let agents wait with a background watcher.** It uses no model turns while idle. Timed wake-ups are the fallback and should stay inside the cache lifetime (`paired.md` section 6).
- **Relay promptly while an exchange is live.** An agent resumed inside its cache lifetime re-reads its context at the cached rate. Resumed later, it pays one full read. That is a one-time cost, so a long break is fine. It is repeated cold resumes that add up.
- **Do not ask an agent to re-read the mailbox history or the protocol.** The read cursor covers it, and anything read twice is carried in context for the rest of the session.

### Where pairing changes spend

1. **Overhead (more).** A second system prompt, shared boundary files read twice, mailbox traffic and the review.
2. **Context relief (less).** A single agent's total input grows roughly with the square of its turn count. Splitting 60 turns into two 30-turn sessions keeps each context roughly 35% to 50% smaller on average, which offsets much of the overhead and avoids lossy compaction.
3. **Waiting (avoidable).** Polling with model turns is the one way to waste a lot. Thirty one-minute wake-ups on a 100k-token context re-read 3M tokens. Even fully cached, that bills like up to 300k fresh input tokens for no work, and each wake-up clutters the context. A wake-up after the cache has expired costs a full-price read of the whole context.

### Estimates by task shape

These are unmeasured estimates in raw tokens, assuming 20k to 120k contexts, working prompt caching and no polling. Replace them with numbers from the log in section 5 as they accumulate.

| Scenario | One agent | Two agents paired | Token multiplier | Wall-clock time | Quality | Verdict |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Small or tightly coupled fix** (1–2 files, 5–10 turns) | 120k – 250k | 250k – 500k | 1.8× – 2.3× | 0.9× – 1.2× | Same | Use one agent |
| **Deep study with architecture audit** (15+ files, cross-check) | 600k – 1.1M | 850k – 1.6M | 1.3× – 1.6× | 0.55× – 0.65× | Significantly higher | Good fit |
| **Medium parallel feature build** (disjoint modules, 25–40 turns) | 1.2M – 2.2M | 1.5M – 2.9M | 1.15× – 1.35× | 0.50× – 0.60× | Higher | Sweet spot |
| **Large multi-repo marathon** (60+ turns, over 150k context if solo) | 4.0M – 8.0M | 3.8M – 7.5M | 0.95× – 1.15× | 0.50× – 0.60× | Much higher | Strongest return |

### Rule of thumb

- **Under about 20 minutes, or inside one file:** stay with one agent. Pairing roughly doubles the tokens for no speedup.
- **Decomposable work of 30 minutes or more across separate repos, worktrees or research tracks:** pair. Expect about 15% to 35% more raw tokens, falling to 0% to 15% on large sessions where a solo context would bloat, in exchange for roughly 35% to 50% less wall-clock time and fewer architectural bugs.

---

## 5. Measured sessions

At the end of each pairing, add a row using each tool's own usage or cost report.

| Date | Task shape | Agents (tool and model) | Usage per agent | Wall-clock | Blocking review findings | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
