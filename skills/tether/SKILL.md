---
name: tether
description: "How the council works when a Ledger venture convenes it on a node (a goal, bet, project, milestone, scenario or escalated assumption). Detects the tether from the brief's Tether block, proposes what venture context to include and exclude from what the launching person can see, takes the person's instructions to ignore or include specific context, keeps vault material local, and returns findings as evidence for the venture's assumptions register, never as a verdict. Read by intake and the chair whenever brief.md carries a Tether block, and by the local thread when someone says convene the council on a Ledger node."
---

# The tether: a council round for a Ledger venture

The Ledger (a separate product that runs a venture's plan) and the council each work alone and each detect the other. This skill is the council's half of the contract in `docs/suite-integration.md`. It changes nothing about a round that has no Tether block.

## Detecting the tether
A round is tethered when `brief.md` has a `## Tether` block, written by the Ledger's side when its user says "convene the council on <node>":

```
## Tether
- venture: <slug>
- venture repo: <path or URL>
- node: <id and title>
- assumption ids: <ids the node leans on>
- launched by: <person>
- context offered: <list of files and state-store rows, each marked include or exclude>
- vault material: none | present (local only)
- return to: <venture repo path>/docs/validation/ and the assumptions register
```

From the council side, a workspace detects a Ledger venture when the principal names one and its repo holds `.ledger/config.md` (or a 1.x `.bdlc/config.md`). The council never reads a venture it was not pointed at.

## Context: propose, then obey
1. **Propose.** List the venture context that bears on the node: canon files, the goal tree around the node, the node's milestones and forecasts, the assumptions it leans on, the scenarios that touch it, recent decisions. Mark each include or exclude with a one-line reason. Offer only what the launching person can see; the person's own vault material is listed separately and marked local only.
2. **Obey.** The launching person can say "ignore <item>" or "include <item>". Their instruction wins over the proposal. Record the final list in the Tether block's `context offered`.
3. **Copy, do not link.** Included material is copied into the effort's `documents/` with its source path, like any supplied document. The council never writes to the venture's state store.

## Vault material stays local
If any included item comes from a vault (the person's private repo beside the venture), the round runs locally only, never as a cloud routine, and the round's outputs are written into that vault's folder, not the workspace repo. Before anything leaves the vault, the Ledger's promotion interview runs on the person's machine. The chair refuses to fire a cloud round on a brief whose `vault material` is `present`, and says why in one line.

## The return: evidence, never a verdict
At round close, in addition to the normal outputs:
- write `<return to>/docs/validation/<date>-council-<effort>.md`: the question, the score with its band, the findings that bear on each assumption id with their ledger IDs, open gaps, and the requests to the principal;
- for each assumption id, a one-line evidence entry the Ledger adds to that row's evidence column, citing ledger IDs. The council does not change the row's status;
- never set a Ledger state, write a critic pass, close a gate, touch the venture's Notion, or call anything a decision.

The venture's critic or its convene reads the evidence and decides. A tethered round is otherwise an ordinary round: same intake, depth, plan, budget and close.
