# Model coverage and evidence (v4.2)

**Reviewed:** October 27, 2026. **Previous review:** September 27, 2026 (the v4.0 snapshot, carried unchanged into v4.1). This reference lists general-purpose text models and related product changes from July through October 2026, then summarizes independent measurements of how current models write. It is a dated snapshot; access differs by plan, region, and surface.

Read this file when a request names a model, asks which versions are covered, or needs release or tell evidence. Ordinary writing can use the core skill without it.

## Verified release timeline

### ChatGPT / OpenAI

| Date (2026) | Model or update | Scope and source |
|---|---|---|
| July 9 | GPT-5.6 Sol, Terra, Luna | General availability across ChatGPT, Codex and API; access differs by tier and surface. [GPT-5.6 announcement](https://openai.com/index/gpt-5-6/) |
| August 6 | GPT-5.6 Sol ChatGPT update; Luna access expansion | A product update within the GPT-5.6 generation. [ChatGPT update](https://openai.com/index/improving-gpt-5-6-sol-in-chatgpt/) |
| September 3 | GPT-6 Astra | API release and an initially limited organizational ChatGPT rollout. [API changelog](https://developers.openai.com/api/docs/changelog), [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) |
| September 22 | GPT-6 Sol, Luna | Text-output API models, also in ChatGPT Work and Codex. [API changelog](https://developers.openai.com/api/docs/changelog), [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) |
| September 29 | GPT-6.1 Sol | API model `gpt-6.1-sol`; ChatGPT Work and Codex for Plus, Pro, Business, Enterprise, and Edu. At launch OpenAI said it was "not yet available in Chat." [Announcement](https://openai.com/index/introducing-gpt-6-1-sol/) |
| October 7 | GPT-6 in ChatGPT Chat for all users | Chat runs GPT-6 Sol for Plus, Pro, Business, and Enterprise and GPT-6 Luna for Free and Go. The release adds Intelligent UI, which lets answers include charts, forms, and other interactive elements. Work and Codex models were unchanged. [Announcement](https://openai.com/index/gpt-6-for-everyone/) |
| October 26 | GPT-6.1 Terra | API model `gpt-6.1-terra`; ChatGPT Work and Codex for Plus, Pro, Enterprise, and Edu. Terra is not offered in Chat. [Announcement](https://openai.com/index/introducing-gpt-6-1-terra/), [Model release notes](https://help.openai.com/en/articles/9624314-model-release-notes) |

GPT-6 Pro is a ChatGPT offering powered by GPT-6 Astra. [ChatGPT model/access guide](https://help.openai.com/en/articles/20001354-gpt-56-and-gpt-6-pro-in-chatgpt) A planned GPT-6.1 Astra was shelved before release; OpenAI confirmed this on September 28. [Reuters](https://www.reuters.com/business/openai-shelves-new-ai-model-after-internal-safety-tests-wsj-reports-2026-09-28/)

**Vendor writing claims:** OpenAI describes GPT-6.1 Terra as combining computer use with "clearer, more natural writing," and described the August GPT-5.6 Sol update as more focused. Independent measurements appear below.

### Claude / Anthropic

| Date (2026) | Model | Scope and source |
|---|---|---|
| July 24 | Claude Opus 5 | Released for Claude and developer use. [Opus 5 announcement](https://www.anthropic.com/news/claude-opus-5) |
| September 1 | Claude Fable 5.1, Mythos 5.1 | Fable is generally available; Mythos has restricted trusted access. They share an underlying model with different safeguards. The newsroom supplies the exact date; the launch page displays only the month. [Launch](https://www.anthropic.com/claude-fable-and-mythos-5-1), [Newsroom](https://www.anthropic.com/news) |
| September 22 | Claude Opus 5.5 | Released. [Opus 5.5 announcement](https://www.anthropic.com/claude-opus-5-5) |
| September 28 | Claude Sonnet 5.5 | Available on all platforms as `claude-sonnet-5-5`. [Sonnet 5.5 announcement](https://www.anthropic.com/claude-sonnet-5-5) |
| October 7 | Claude Haiku 5.5 | Available on all platforms as `claude-haiku-5-5`. [Haiku 5.5 announcement](https://www.anthropic.com/claude-haiku-5-5) |

**Vendor writing claims and guidance:** Anthropic reports clearer, more natural communication and better adherence to writing instructions for Opus 5.5, and says Sonnet 5.5 "writes more clearly than our previous generation of models." Its [prompting guide for Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1) defines mannered prose as writing that "substitutes metaphor and flourish for direct statement" and suggests naming the pattern in the prompt. The same guide notes that Fable 5.1 uses less bold and fewer headers and lists than earlier models, and recommends replacing blanket anti-formatting rules with rules that say when formatting helps.

### Gemini / Google

| Date (2026) | Model | Scope and source |
|---|---|---|
| July 21 | Gemini 3.6 Flash, 3.5 Flash-Lite | General text-capable models. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/) |
| August 13 | Gemini 3.7 Flash | Next Flash release. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-3-7-flash/) |
| September 2 | Gemini 3.8 Flash | Stable Flash release. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/) |
| September 30 | Gemini 4 Argon (announced) | Initial access for trusted cyber defenders through Google's Fairwind Program. [Announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) |
| October 13 | Gemini 4 Argon (general availability) | API model `gemini-4-argon` in AI Studio and the Gemini platform; Gemini app and AI Mode for Google AI Pro and Ultra subscribers. [Availability post](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/), [API release notes](https://ai.google.dev/gemini-api/docs/changelog) |

The API registry lists stable models separately from previews, and app labels can differ from API IDs. Live, TTS, image, video, embedding, and specialist Cyber releases are outside this list. [Release/deprecation registry](https://ai.google.dev/gemini-api/docs/deprecations), [Model catalog](https://ai.google.dev/gemini-api/docs/models)

**Vendor writing claims:** Google says Argon "follows style instructions better than any of our previous Gemini models," answers "with less hedging," and "skips clichés." Graphite's October 21 measurement found six stock phrases in Argon's test articles at 10 to 70 times the human rate (see below).

**Product change:** On September 30, 2026, Google added skills to the Gemini app and said skills will replace Gems; existing Gems will be converted automatically. A skill can be uploaded as a `SKILL.md` file, or as a folder or `.zip` with `SKILL.md` in its main folder. [Gemini Apps Help](https://support.google.com/gemini/answer/17094296)

### Grok / SpaceXSI (formerly xAI)

| Date (2026) | Model | Scope and source |
|---|---|---|
| July 16 | Grok 4.5 | Launch for developer/agent surfaces; consumer rollout followed separately. [Launch](https://x.ai/news/grok-4-5) |
| August 12 | Grok 4.6 | Initial launch in Grok Build and Cursor; API availability is documented separately. [Launch](https://x.ai/news/grok-4-6), [API release notes](https://docs.x.ai/developers/release-notes) |
| September 21 | Grok 4.7 | Latest general text model as of this review; API model `grok-4.7`, also in Grok Build and Cursor. [Launch](https://x.ai/news/grok-4-7), [API release notes](https://docs.x.ai/developers/release-notes) |

API release notes from September 22 through October 27 cover a new request field and voice and transcription models, including Grok Voice 3.0 on October 14. The provider's developer documentation now uses the name SpaceXSI (SpaceX Super Intelligence); the API host is still `api.x.ai`. Do not equate the Grok brand with a requested voice or assume every consumer surface uses the newest API model.

## Independent evidence on model tells

### Graphite, "AI Tells" (September 16, 2026) and follow-ups

Graphite compared 10,000 human-written web articles published before ChatGPT's launch with 90,000 AI-generated articles on the same topics, 10,000 from each of nine models: GPT-4.1, GPT-5, GPT-5.6 Sol, GPT-6 Astra, Claude Opus 4, Opus 4.6, Opus 5, Gemini 2.5 Pro, and Gemini 3.1 Pro. A tell is a word, phrase, or frame used at least twice as often as in the human articles. Follow-ups added Claude Opus 5.5 (October 1) and Gemini 4 Argon (October 21). [Study](https://graphite.io/five-percent/research/ai-tells), [Opus 5.5 update](https://graphite.io/five-percent/research/ai-tells-opus-5-5-update), [Gemini 4 Argon update](https://graphite.io/five-percent/research/ai-tells-gemini-4-argon-update)

Findings relevant to editing:

- Each family has its own tells: 65% appeared in only one family. Between the two latest versions in each family, 55% to 72% of tells were unique to one version.
- GPT-6 Astra used corrective framing ("rather than," "not just," "not simply," "does not") about 12 times as often as human writers, up from about 3 times for GPT-4.1. Frequent Astra frames included "the ___ is not simply" (576 times the human rate), "matters because" (357x), "without requiring" (70x), "dependable" (59x), and "practical" (26x).
- Claude Opus 5 favored "less like a ___ and more like" (105x), "rather than merely" (160x), superlatives such as "single most," and "is genuinely." Opus 5.5 used "is genuinely" far less and leaned toward helper wording: "is especially helpful," "can help you," "makes it easier," and "helps you avoid" each appeared 5 to 12 times as often as in Opus 5.
- Gemini 3.1 Pro used intensifiers ("incredibly," "absolutely," "entirely," "highly") about 13 times the human rate, favored formal transitions ("furthermore," "additionally"), and almost never used contractions. "Furthermore" appeared in 45% of Gemini 4 Argon's articles, and Argon used the stock phrases "fast-paced world," "half the battle," "bridges the gap," "crystal clear," "heavy lifting," and "gold standard" at 10 to 70 times the human rate.
- Human articles averaged about 3.1 em dashes per 1,000 words. GPT-6 Astra used about one-eighth as many, Claude Opus 5 about as many, Gemini 4 Argon about 38% fewer, and Gemini 3.1 Pro and Claude Opus 5.5 almost none.
- Sentence length varied much less in AI articles, with a standard deviation of about 6 to 8 words against about 17 in human articles. Human articles used far more exclamation marks, parenthetical asides, first person, direct address, and small anecdotes.
- Mannered prose, scored by Claude Opus 5 using Anthropic's definition, ran at about 1.2 times the human score for GPT-6 Astra, 1.6 for Opus 5.5, 2.5 for Opus 5 and Gemini 3.1 Pro, and 2.9 for Gemini 4 Argon.
- Older well-known tells such as "delve," "crucial," and "it is important to note" became less frequent in every family, while new tells took their place.

Graphite's stated limits: the corpus is web articles generated from one fixed prompt, the human articles predate ChatGPT, the mannered-prose scorer is itself a Claude model, and the results cover only the versions tested. Graphite advises against judging authorship from individual tells. This skill uses the findings as review prompts.

### Wikipedia: Signs of AI writing (October 2026 revision)

WikiProject AI Cleanup's field guide has changed substantially since the March 2026 copy archived in this project's repository. Changes relevant to general prose, as of [revision 1382015304](https://en.wikipedia.org/w/index.php?title=Wikipedia:Signs_of_AI_writing&oldid=1382015304) (October 26, 2026):

- Em-dash overuse moved to "Historical indicators," dated 2022 to September 2026. The section says recent models increasingly avoid em dashes and cites a July 2026 Economist analysis in which only Claude used them more than professional writers.
- A new "mid-2026 to present" entry covers corrective disclaimers: "should be treated as X rather than Y," cautions that the information "does not establish" a conclusion, and, less reliably, "should not be confused with." The guide reports these as rare before the July 2026 release of GPT-5.6.
- New entries cover vague connection wording ("associated with," "in connection with") and the reversed negative parallelism "Y rather than X."
- The AI-vocabulary list now groups words by era. Its mid-2026 (GPT-6) group includes "challenge," "clearer," "dependable," "foster," "leverage," "matters," "practical," "prioritize," "quietly," and "steady," with shorter sentences and more periods and commas.
- Elegant variation (synonym cycling) moved to historical indicators.
- A new "Differences between LLMs" section summarizes research that each model and version writes in its own idiolect.

The guide is written for Wikipedia edits. Its authors describe it as a set of observations and note that text showing these signs is not necessarily AI-generated.

## Editorial checks for all four families

These checks combine editorial practice with the measurements above. Apply a check only when the draft shows the problem:

- Remove assistant preambles, unsolicited follow-up offers, and process narration from an article, memo, or caption. Keep an explanation of the reasoning when the requested format needs it.
- Cut stock reassurance, praise, helper boilerplate ("can help you," "makes it easier"), motivational hooks, and forced jokes. Match the requested voice; sarcasm and empathy can be appropriate when the context earns them.
- Keep a corrective limit ("does not establish," "should be treated as") only where a reader could otherwise draw the wrong conclusion, and state it once.
- Replace rating words, intensifiers, importance flags, and tradeoff-free promises with supported details. Never invent names, numbers, quotes, citations, or lived experiences to make text seem specific.
- Check whether each citation supports its nearby claim, whether information is current, and whether uncertainty survived the rewrite. Retrieved snippets and polished summaries still need verification.
- Merge repeated claims and unnecessary headings or bullets. Keep requested lists, comparisons, and templates intact, and add structure back when a reader needs it; some current models under-format.
- Read for repeated sentence shapes, a narrow band of sentence lengths, and canned endings. Revise for meaning and flow; do not impose a sentence-length quota, an arbitrary list size, or a punctuation count.

The skill edits language and structure. It cannot identify authorship or guarantee detector results. No new model outputs were generated for this review; the measured patterns come from the sources cited above. For future updates, verify a dated official release, record its access status, and prefer measured studies or actual drafts over impressions before adding a model-specific pattern.
