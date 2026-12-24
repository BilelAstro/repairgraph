# RepairGraph

**What is broken, what fixes it, and is it worth it?**

RepairGraph is a local-first repair knowledge graph. Devices, parts,
symptoms, causes and fixes are nodes; the edges between them carry the
evidence. Give it a device and its symptoms and it ranks the likely causes,
then ranks the fixes by evidence × success rate, penalised by cost, time and
difficulty — and tells you plainly whether to repair or replace.

Zero dependencies. Node ≥ 18. No account, no cloud, your repair history
never leaves your machine.

## Quick start

```bash
node bin/repairgraph.js list
node bin/repairgraph.js diagnose smartphone wont-charge battery-drains-fast
node bin/repairgraph.js diagnose laptop overheating --labor 30 --html report.html
node bin/repairgraph.js plan replace-phone-battery
node bin/repairgraph.js log add smartphone clean-charge-port ok --cost 0 --minutes 10
node bin/repairgraph.js log stats
```

```
smartphone: wont-charge, battery-drains-fast  →  verdict: REPAIR

1. Replace phone battery  [Worn-out battery]  evidence 100% · success 92% · $25 · 45min · difficulty 3/5
   parts: Phone battery
   ⚠ Swollen battery: do not puncture or heat. Discharge below 25% first.
2. Clean charge port  [Lint / debris in charge port]  evidence 50% · success 70% · $0 · 10min · difficulty 1/5
```

## How it ranks

1. **Cause score** — each symptom points at causes with a weight. Two
   symptoms agreeing on one cause beat one symptom alone.
2. **Fix value** — `evidence × success / (1 + cost/100 + minutes/240 + difficulty penalty)`.
   A free 10-minute fix with decent odds outranks an expensive part swap.
3. **It learns** — log your real repairs (`log add ... ok|fail`) and the
   observed success rate is blended with the prior, so fixes that keep
   failing on your bench sink in the ranking.
4. **Repair vs replace** — best fix over 60% of replacement value →
   `replace`; over 35% → `repair-if-you-love-it`; otherwise `repair`.
   Add `--labor 30` to price your time honestly.

## Library

```js
import { seedGraph, diagnose, plan, RepairLog } from 'repairgraph';

const graph = seedGraph();
const r = diagnose(graph, 'washing-machine', ['wont-drain', 'leaking']);
console.log(r.verdict, r.best.name);
console.log(plan(graph, r.best.id).steps);
```

The graph is plain data: `graph.toJSON()` / `RepairGraph.fromJSON(...)`,
`graph.path('smartphone', 'clean-charge-port')` walks
device → symptom → cause → fix. Add your own devices, parts and fixes with
`addNode` / `addEdge`; `graph.validate()` checks every cause has a fix and
every fix has cost/time/difficulty.

## Seed knowledge

3 devices (smartphone, laptop, washing machine), 16 fixes with rough USD
part costs, bench minutes, difficulty 1–5, prior success rates, required
parts/tools, part-fit checks and safety warnings where they matter
(swollen batteries, water + electricity, broken glass).

Costs are estimates, not quotes. Safety warnings are reminders, not a
substitute for the service manual. If a repair involves mains electricity,
gas, or a swollen lithium battery, consider a professional.

## Tests

```bash
npm test   # 13 tests, node:test, no dependencies
```

## Roadmap

- More devices (e-bike, fridge, printer, game console)
- Import/export community knowledge packs as JSON
- Photo-to-symptom helper (local model, optional)
- Parts price lookup (opt-in, online)

MIT © Bilel Jammazi — https://bileljammazi.cv
