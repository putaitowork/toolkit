# AI tells review

A second-pass checker that flags AI writing tells in a draft and
produces a clean rewrite. Catches the vocabulary, structure,
tone, and punctuation patterns that read as machine-written.

The skill itself is in [SKILL.md](./SKILL.md).

## Install

Three options. Pick whichever fits how you already work.

### 1. Claude Project (web app)

Open the Claude web app, create or open a Project, and add
[SKILL.md](./SKILL.md) to the project's knowledge. From then on,
any conversation in that project will use the catalogue when you
ask it to audit or rewrite a draft.

### 2. Local Claude Code skills folder

If you use Claude Code in your terminal, save the file as:

```
~/.claude/skills/ai-tells/SKILL.md
```

The skill auto-invokes when you ask Claude Code to humanise a
draft, edit for AI tells, or remove the machine smell. You can
also call it explicitly.

To pull the latest version directly:

```
mkdir -p ~/.claude/skills/ai-tells
curl -o ~/.claude/skills/ai-tells/SKILL.md https://raw.githubusercontent.com/Leadforwd/putaitowork-toolkit/main/skills/ai-tells/SKILL.md
```

### 3. System prompt slot

Paste the full contents of [SKILL.md](./SKILL.md) into the
system-prompt field of any model: a Custom GPT, the Claude
desktop app's project instructions, the system-prompt slot of
your IDE assistant, anywhere a model takes a long-running
instruction.

## Updating

The catalogue refreshes every quarter as language-model verbal
habits shift. Refresh by re-pulling SKILL.md, or pin to a
release tag if you prefer stable.

Tags follow `ai-tells-YYYY-MM` (e.g., `ai-tells-2026-05`). See
the [CHANGELOG](../../CHANGELOG.md) for what changed in each
revision.

## Use

Once installed, ask the model to audit or rewrite. The skill
handles the rest. Examples:

- "Audit this draft for AI tells. Density score, no rewrite."
- "Audit and rewrite the draft below. Keep my voice."
- "Read this and tell me if the tell density is heavy enough to
  redo from scratch."

The catalogue is descriptive, not opinionated. Calibration about
when to apply the review (anything attributable to you and read
outside your team) lives in the [SKILL.md](./SKILL.md) itself.

## Licence

MIT, see [LICENSE](../../LICENSE).
