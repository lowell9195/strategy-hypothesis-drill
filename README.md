# Strategy Hypothesis Drill

**Repository:** https://github.com/lowell9195/strategy-hypothesis-drill

A Claude [Agent Skill](https://docs.claude.com) that turns vague strategic thinking into a single **falsifiable hypothesis** — then designs the cheapest test for it and a portfolio of independent backup approaches.

Most strategy conversations stall because the *question* is pitched one level of abstraction too high. Framings like "go wide or deep" or "move fast or move deliberately" make everyone in the room sound smart while letting them skip the hard, specific thinking about which concrete bet wins which concrete customer. The truth is always one level down. This skill drags the thinking down there — and keeps it there.

It is a sparring partner, not a cheerleader. It refuses comfortable abstractions, attacks the weakest assumption, and won't let you stop at a conclusion that merely *sounds* like strategy.

---

## What it does

When you're reasoning through a product, market-entry, positioning, prioritization, or build/buy/partner decision, the skill runs two phases:

**Phase 1 — Sharpen the question into a hypothesis**
1. Catch the abstraction (and refuse the binary on its own terms)
2. Drill one level down — until you hit a specific customer, capability, or number
3. State it as one sentence, then decompose into the assumptions it hides
4. Find the load-bearing assumption (importance × uncertainty); flag internal tension and scope creep
5. Make it falsifiable

**Phase 2 — Pressure-test the structure and design the test**
6. Separate the goal from the method (is the hypothesis the *reason* or the *method*?)
7. The must-win inversion — if the arena is non-negotiable, hold the *method* more loosely, not less
8. Identify the likely failure mode (demand / execution / economics)
9. Design the cheapest test that reveals *which* failure mode it is — sensor before heavy execution
10. Build a backup portfolio where each option fails for an *independent* reason

It also carries solo self-checks (discomfort check, asset-removal test, premortem, adversarial reader) so you can run the drill without a partner.

---

## Install

A skill is just a folder with a `SKILL.md`. Pick your setup:

**Claude.ai / Claude Desktop**
Settings → Capabilities/Skills → upload the `.skill` file (or the `strategy-hypothesis-drill/` folder).

**Claude Code**
Place the `strategy-hypothesis-drill/` folder in your skills directory (e.g. commit it into your project's skills folder so everyone on the repo gets it).

Once installed, you don't have to invoke it by name — just talk through a strategy problem and it activates when a comfortable abstraction is about to go unexamined.

---

## Try it

Paste any of these and watch it work:

- "Should we go wide or deep with our product next quarter?"
- "Here's our hypothesis: [paste]. Is this actually a good hypothesis?"
- "We've decided this market is essential and our plan is to recruit creators. How do I test this?"
- "We want to expand to a new market — fast and light, or slow and heavy?"

A good run ends not with reassurance but with: a sharpened falsifiable hypothesis, the cheapest next test that reveals *why* it would fail, and a backup sequence.

---

## Why "one level down"

The spine of this skill is the idea that real strategic questions live one level below the abstract framings people reach for. It draws on a few established methods — the 5 Whys for drilling down, assumption mapping and the Riskiest Assumption Test for decomposition, premortems for surfacing weak links, and Popperian falsifiability for the test itself — stitched into a single repeatable loop.

## License

[MIT](LICENSE) — free to use, modify, and redistribute. Improvements via pull request are welcome.
