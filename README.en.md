# anti-slop-writing

**v4.3 · December 23, 2026**

[Bahasa Indonesia](README.md)

anti-slop-writing is a reusable set of writing and editing instructions. It helps AI produce clearer, more specific writing that fits the writer's voice.

Use the text directly in a writing conversation, or import a `.skill` package if your platform supports skill imports.

## Download or view Lite

Choose a language and size. For most people, choose **Full** if your platform can import a package; choose **Lite** to paste text into a chat or instruction field.

| Package | Bahasa Indonesia | English |
|---|---|---|
| Full | [Download `.skill`](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3/downloads/anti-slop-writing-id.skill) · [View SKILL.md](indonesian/SKILL.md) | [Download `.skill`](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3/downloads/anti-slop-writing-en.skill) · [View SKILL.md](english/SKILL.md) |
| Lite | [Download `.skill`](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3/downloads/anti-slop-writing-id-lite.skill) · [View Lite text](indonesian/SKILL-lite.md) | [Download `.skill`](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3/downloads/anti-slop-writing-en-lite.skill) · [View Lite text](english/SKILL-lite.md) |

See the changes and all packages in the [v4.3 release](https://gitlab.com/adenaufal/anti-slop-writing/-/releases/v4.3).

## Choose Full or Lite

| | Full | Lite |
|---|---|---|
| Includes | Complete guide and language-specific references | Core guidance in a shorter form |
| Suited to | Skill imports (Claude, Gemini, ChatGPT), projects, or instructions that support reference files | Pasting into a chat or a smaller instruction field |
| Keep in mind | Longer; file support and limits depend on the platform | Can still exceed some field limits; select and paste what fits |

Not every chat accepts files or has a custom-instructions field. Projects and skills also depend on the features and limits of your account. If unsure, paste the Lite text into the conversation you are using.

## Start without installing

1. Open [English Lite](english/SKILL-lite.md) or [Bahasa Indonesia Lite](indonesian/SKILL-lite.md).
2. Copy from the main `# Anti-Slop...` heading onward. Skip the metadata block at the top, between the `---` lines.
3. Paste it at the start of a writing conversation, then add your draft or request.

Ready-to-use prompt:

> Use the writing guide above to edit this draft. Preserve its facts, meaning, level of certainty, and the writer's voice. Change only what makes it less clear or natural.

If you use Claude.ai, download a package from the table and follow [Claude's official instructions for importing a skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude). A `.skill` package is a ZIP archive; if the uploader accepts only `.zip`, change the file extension to `.zip` without extracting or repacking it. The Gemini app and ChatGPT (Business, Enterprise, Healthcare, Edu) now accept skill uploads too; see the [installation guide](INSTALL.md). Other platforms may use a different import process or may not support skill imports.

## Editing example

Constructed editorial exercise. Source facts: only the trial is delayed; the launch has not been cancelled; a new date has not been set.

**Before:** “A postponement of the trial has been carried out by the team, while a cancellation of the launch has not been carried out and a determination of a new date has not been made.”

**After:** “The team has postponed the trial. The launch has not been cancelled, and a new date has not been set.”

“Has not been” remains part of the meaning. Changing it to “the launch will not be cancelled” would add a promise absent from the source.

## What's new in v4.3

- Model coverage now runs through December 23, 2026: GPT-6.2 Astra and Sol, GPT-6.3 Astra, Claude Fable 5.2, Opus 5.6, and Sonnet 5.6, plus Gemini 4 Carbon, Hydrogen, Neon, and Gemini Helium. Gemini 4 Argon has been shut down. Grok 4.7 is still SpaceXSI's latest text release.
- New rules for checking an edit: compare it with the original, remove small words added without a reason, and keep the writer's rhythm. A shortened draft must still include the steps and uncertainty its reader needs.
- New review prompts: source-listing phrases ("is listed in", "was identified by") and influence claims ("has shaped discussions about").
- The em-dash and sentence-length notes are narrower, because November and December measurements gave mixed results across models and genres.
- First evidence for Indonesian from two studies (one small essay study and one pragmatics study read only as an abstract), and a note on text watermarks.
- Updated installation steps: custom GPTs are retired, the skill upload menus in ChatGPT and Claude have moved, skills are available in Google Workspace, and the GitHub Copilot, Copilot Studio, and API examples are corrected.

Earlier changes are recorded in the [release tags](https://gitlab.com/adenaufal/anti-slop-writing/-/tags) and commit history.

## For technical users

### Install as a skill

Each skill has its own folder containing `SKILL.md`. To install from source:

1. Clone the repository to a working location, then choose **one language folder**: `english/` or `indonesian/`.
2. Copy `SKILL.md` for Full, or copy `SKILL-lite.md` and name it `SKILL.md` for Lite. Include the `references/` folder for the same language.
3. Use the skill folder name in the table below. It matches the `name` in the file's metadata.

| Language | Full folder | Lite folder |
|---|---|---|
| Bahasa Indonesia | `anti-slop-writing-id` | `anti-slop-writing-id-lite` |
| English | `anti-slop-writing` | `anti-slop-writing-lite` |

Claude Code reads personal skills from `~/.claude/skills/<skill-name>/SKILL.md` and project skills from `.claude/skills/<skill-name>/SKILL.md`. Other platforms have their own locations and activation rules. This repository's root holds the source; its skill files live inside the language folders.

For the `AGENTS.md`, `GEMINI.md`, and `system-prompt.md` adapters, follow the [platform installation guide](INSTALL.md) and include the same language's `references/`. Merge the rules with your existing instructions to preserve them.

### Source map

- `english/` and `indonesian/`: Full and Lite skills, adapters, and language references.
- `*/references/language-editing.md`: language-editing route and examples.
- `*/references/model-coverage.md`: dated model release notes, sources, and a summary of measured tell studies.
- `evaluations/`: v4.1 synthetic scenarios and outputs, plus the v4.2 and v4.3 research and validation records.
- `scripts/build_skills.py`: validates sources and builds or checks the four packages.

Build packages with `python scripts/build_skills.py`. Check existing packages without rewriting them with `python scripts/build_skills.py --check`.

## Evaluation limits

The [v4.3 record](evaluations/v4.3.md) lists the research sources and package checks for this release; no new model generations were run. The latest behavioral test remains the [v4.1 evaluation](evaluations/v4.1.md): 8 scenarios (4 per language) and 16 Full/Lite outputs from `gpt-6-luna` at medium reasoning. This is a small check of the instructions, not a benchmark of all providers or models. The guide cannot guarantee detector results, and detectors cannot reliably establish authorship. The tell rates in the [model reference](english/references/model-coverage.md) come from third-party studies, almost all of English-language text. Some were produced by companies that sell writing tools and have not been peer reviewed.

## Sources and credits

- Language guidance: [English](english/references/language-editing.md) · [Bahasa Indonesia](indonesian/references/language-editing.md)
- Model notes: [releases, dates, sources, and tell studies](english/references/model-coverage.md)
- [Wikipedia: Signs of AI Writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- Graphite (2026), [AI Tells](https://graphite.io/research/ai-tells), with updates for [Opus 5.5](https://graphite.io/research/ai-tells-opus-5-5-update) and [Gemini 4 Argon](https://graphite.io/research/ai-tells-gemini-4-argon-update)
- Anthropic, [Prompting Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1) (definition of mannered prose)
- Zavus (2026), [AI writing tells](https://zavus.ai/research/ai-writing-tells-2026/) · Mnemosyne (2026), [What gives away AI writing](https://mnemosyneresearch.com/findings/what-gives-away-ai-writing)
- [Study of 1,501 edited abstracts](https://link.springer.com/article/10.1186/s41073-026-00269-0), Research Integrity and Peer Review (2026) · [Study of Indonesian essays](https://journal.unpas.ac.id/index.php/pendas/article/view/65123), Pendas (2026)
- Kobak et al. (2024), [Delving into LLM-assisted writing](https://arxiv.org/abs/2406.07016)
- [@mkbijaksana](https://x.com/mkbijaksana/status/2027714311330627877) · Wikipedia [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)

## License

MIT. See [LICENSE](LICENSE).
