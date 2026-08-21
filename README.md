# WorldClass

An agent skill that raises any deliverable to a named world-class bar for
design, appeal, and taste.

Ask for "a worldclass email set for this promotion" and the agent will not just
try harder. It names the best real practitioners of that exact craft (the best
email marketer, the best direct-response copywriter, the best brand designer),
extracts the concrete principles they would apply, builds the deliverable to
that bar, and proves it with a scored taste gate — citing evidence in the
artifact itself.

## Install

### As a Cursor plugin

Clone this repository into Cursor's local plugin directory — the plugin
manifest and skill are discovered automatically:

```bash
git clone https://github.com/jeremyA888/worldclass ~/.cursor/plugins/local/worldclass
```

### As a plain agent skill

Symlink the skill directory (not the repo root) into your agent's skills
directory. The folder name must remain `worldclass`.

```bash
# Claude Code
ln -s /path/to/worldclass/skills/worldclass ~/.claude/skills/worldclass

# Codex
ln -s /path/to/worldclass/skills/worldclass ~/.codex/skills/worldclass

# Cursor (also discovers Claude/Codex skill directories)
ln -s /path/to/worldclass/skills/worldclass ~/.cursor/skills/worldclass
```

## Use

Say any of:

- "Make me a worldclass email set for this promotion"
- "Make this landing page world-class"
- "I want a worldclass launch deck"

The agent responds with the artifact plus a compact `Reference class & bar`
block: who set the bar, which principles were applied, the taste-gate scores
with evidence, and the one honest residual weakness.

## How it works

1. **Name the craft** — a "promotion email set" is email marketing plus
   direct-response copy plus brand design.
2. **Assemble the reference class** — 2-4 named practitioners or companies,
   each justified by a named piece of public work, not a reputation.
3. **Extract the operating principles** — 3-5 checkable moves per exemplar,
   merged into a 6-10 principle bar. "Subject line under 45 characters with a
   curiosity gap" counts; "make it premium" does not.
4. **Ledger the claims** — every factual claim the brief didn't supply is
   marked supplied, source-verified, or placeholder. Invented facts can't
   ship, no matter how good they sound.
5. **Make the thing** — the bar is applied during creation, not after. Related
   deliverables freeze one shared system block first, so an email set and its
   landing page can't drift into two brands.
6. **Run the taste gate** — five weighted dimensions scored 0-1000, each with
   evidence that proves that specific dimension; below 850 forces a revision
   of the weakest dimension. Self-invented moves can raise distinctiveness but
   never reference fidelity.
