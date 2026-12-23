# Model coverage and evidence (v4.3)

**Reviewed:** December 23, 2026. **Previous review:** October 27, 2026 (v4.2). This reference lists general-purpose text models and related product changes from July through December 2026, then summarizes independent measurements of how current models write. It is a dated snapshot; access differs by plan, region, and surface.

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
| October 26 | GPT-6.1 Terra | API model `gpt-6.1-terra`; ChatGPT Work and Codex for Plus, Pro, Business, Enterprise, and Edu. At launch it was not offered in Chat. [Announcement](https://openai.com/index/introducing-gpt-6-1-terra/), [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), [Model release notes](https://help.openai.com/en/articles/9624314-model-release-notes) |
| October 29 | GPT-6 in Chat, style update | More concise replies and less "overly flattering language" for Free, Go, and signed-out users; on Plus and Pro it changed only the fallback model. [Model release notes](https://help.openai.com/en/articles/9624314-model-release-notes) |
| November 17 | GPT-6.2 Astra, GPT-6.2 Sol | API models `gpt-6.2-astra` and `gpt-6.2-sol`; also in ChatGPT Work and Codex for Plus, Pro, Business, Enterprise, and Edu, starting in preview. [Announcement](https://openai.com/index/introducing-gpt-6-2-astra-sol/), [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), [Business release notes](https://help.openai.com/en/articles/11391654-chatgpt-business-release-notes), [API changelog](https://developers.openai.com/api/docs/changelog) |
| November 23 | GPT-6.2 in ChatGPT Chat | Chat moved to a version of GPT-6.2 Sol for Plus, Pro, Business, and Enterprise, with Enterprise subject to admin settings. OpenAI's model guide lists GPT-6 Luna as the default for Free and Go. [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), [Model guide](https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt) |
| December 11 | GPT-6.3 Astra | OpenAI's flagship as of this review; API model `gpt-6.3-astra`, with a staged rollout in ChatGPT and Codex for Plus, Pro, Business, Enterprise, and Edu. [Announcement](https://openai.com/index/introducing-gpt-6-3-astra/), [API changelog](https://developers.openai.com/api/docs/changelog) |
| December 14 | Chat and Work combined | ChatGPT began removing the separate Chat and Work tabs on Plus, Pro, and Business; Enterprise starts in beta. Codex stays separate. [Help article](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt) |

OpenAI's API guide currently suggests GPT-6.3 Astra for complex work, GPT-6.2 Sol to balance capability and cost, and GPT-6 Luna for high volume. GPT-6.1 Terra remains the newest Terra. `gpt-6.1-sol` still works, but `gpt-6.2-sol` succeeds it at the same token price. [Models](https://developers.openai.com/api/docs/models) On the ChatGPT Pro plan, the Pro position on the default slider now uses GPT-6.3 Astra. Where a separate Chat picker remains, its "6 Pro" entry is still GPT-6 Pro, powered by GPT-6 Astra. [Model guide](https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt)

**Retirements:** The original `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, and `o3` API models shut down on December 11, 2026. [Deprecations](https://developers.openai.com/api/docs/deprecations) OpenAI set December 23 as the target date to retire GPT-5.6 Sol in Chat and GPT-5.6 Sol and Terra in Work and Codex; completion was not confirmed when this review closed. [Model release notes](https://help.openai.com/en/articles/9624314-model-release-notes) Custom GPTs reached their standard retirement date on December 11, 2026. [Retirement FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq) A planned GPT-6.1 Astra was shelved before release; OpenAI confirmed this on September 28. [Reuters](https://www.reuters.com/business/openai-shelves-new-ai-model-after-internal-safety-tests-wsj-reports-2026-09-28/)

**Vendor writing claims:** OpenAI describes GPT-6.1 Terra as combining computer use with "clearer, more natural writing," and described the August GPT-5.6 Sol update as more focused. It says documents from GPT-6.2 Astra "read less like AI," with "fewer generic takeaways and less filler," and that GPT-6.2 Sol "writes clearly and naturally." Its [GPT-6.2 developer guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra) adds two cautions for editors: the model is "more concise and direct by default," so older "be concise" instructions need another look, and in long tasks it "can carry shorthand from its reasoning" into the final answer. The same guide suggests this instruction for editing: "preserve the author's content and wording." Independent measurements appear below.

### Claude / Anthropic

| Date (2026) | Model | Scope and source |
|---|---|---|
| July 24 | Claude Opus 5 | Released for Claude and developer use. [Opus 5 announcement](https://www.anthropic.com/news/claude-opus-5) |
| September 1 | Claude Fable 5.1, Mythos 5.1 | Fable is generally available; Mythos has restricted trusted access. They share an underlying model with different safeguards. The date comes from the platform release notes; the launch page itself was published later in September. [Launch](https://www.anthropic.com/claude-fable-and-mythos-5-1), [Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) |
| September 22 | Claude Opus 5.5 | Released. [Opus 5.5 announcement](https://www.anthropic.com/claude-opus-5-5) |
| September 28 | Claude Sonnet 5.5 | Available on all platforms as `claude-sonnet-5-5`. [Sonnet 5.5 announcement](https://www.anthropic.com/claude-sonnet-5-5) |
| October 7 | Claude Haiku 5.5 | Available on all platforms as `claude-haiku-5-5`. [Haiku 5.5 announcement](https://www.anthropic.com/claude-haiku-5-5) |
| November 9 | Claude Fable 5.2, Mythos 5.2 | `claude-fable-5-2` is generally available; `claude-mythos-5-2` is limited to verified organizations. They share an underlying model. [Launch](https://www.anthropic.com/claude-fable-and-mythos-5-2) |
| December 21 | Claude Opus 5.6, Sonnet 5.6 | API models `claude-opus-5-6` and `claude-sonnet-5-6`. Both are on paid Claude plans, and Sonnet 5.6 is the default on Free. On Enterprise they are off by default until an owner turns them on; Anthropic says Enterprise access and defaults update on January 5 unless an owner opts out. [Announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), [Claude changelog](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) |

Haiku 5.5 is still the newest Haiku. Opus 5.5 and Sonnet 5.5 remain active on the API. Claude Sonnet 4.5 was retired from the Claude API on November 30, 2026, and Opus 4.5 is scheduled to follow on January 22, 2027. [Models overview](https://platform.claude.com/docs/en/models/overview), [Deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)

**Vendor writing claims and guidance:** Anthropic reports clearer, more natural communication and better adherence to writing instructions for Opus 5.5, and says Sonnet 5.5 "writes more clearly than our previous generation of models." Its [prompting guide for Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1) defines mannered prose as writing that "substitutes metaphor and flourish for direct statement" and suggests naming the pattern in the prompt. The same guide notes that Fable 5.1 uses less bold and fewer headers and lists than earlier models, and recommends replacing blanket anti-formatting rules with rules that say when formatting helps.

Guides for the newer models refine that advice:

- [Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2): a hard cap such as "one instruction per sentence, in 20 words or fewer" can make prose choppy. Its sample prompt still asks for short sentences and plain words, uses "flowing prose where ideas connect," and keeps bullets for separate items.
- [Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6): remove older rules that "drop grammar for brevity." The model can run slightly over a word limit. Anthropic also says it writes more concisely than Opus 5.5 and is, in rare cases, [too terse for detailed work](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6).
- [Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6): it follows formatting instructions so closely that an anti-Markdown rule written for an earlier model can remove lists the reader needs.

### Gemini / Google

| Date (2026) | Model | Scope and source |
|---|---|---|
| July 21 | Gemini 3.6 Flash, 3.5 Flash-Lite | General text-capable models. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-6-flash-3-5-flash-lite-3-5-flash-cyber/) |
| August 13 | Gemini 3.7 Flash | Next Flash release; deprecated October 8, with API requests routed to 3.8 Flash. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-3-7-flash/), [API release notes](https://aistudio.google.com/docs/changelog) |
| September 2 | Gemini 3.8 Flash | Stable Flash release. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/) |
| September 30 | Gemini 4 Argon (announced) | Initial access for trusted cyber defenders through Google's Fairwind Program. [Announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) |
| October 13 | Gemini 4 Argon (general availability) | Launched as `gemini-4-argon` in the API, and in the Gemini app and AI Mode for Google AI Pro and Ultra. **Retired:** since December 15, requests from existing projects route to Gemini 4 Carbon and new projects cannot call the ID. [Availability post](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/), [Deprecations](https://aistudio.google.com/docs/deprecations) |
| November 10 | Gemini 4 Carbon | API model `gemini-4-carbon`; Gemini app and AI Mode for Google AI Ultra. Announced October 28 with restricted access. [Availability post](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) |
| November 12 | Gemini 4 Hydrogen | API model `gemini-4-hydrogen`; rolled out to all Gemini app users. Succeeded by Helium in December; the ID is still active. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) |
| November 18 | Gemini 4 Neon | API model `gemini-4-neon`; Gemini app for Google AI Pro and Ultra. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) |
| December 18 | Gemini Helium | API model `gemini-helium` (no "4" in the ID), Google's default general-purpose model as of this review; in the Gemini app for all users. [Launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), [Latest model guide](https://aistudio.google.com/docs/latest-model) |

`gemini-3.8-flash` is still a stable ID, but Google calls it a previous-generation model and suggests `gemini-helium` as the upgrade. [Model catalog](https://aistudio.google.com/docs/models), [Choosing a model](https://aistudio.google.com/docs/choosing-a-model) In the Gemini app, Auto picks between Helium and an unnamed lightweight model; subscribers can also select Helium, Neon, or Carbon, depending on plan. [Gemini Apps Help](https://support.google.com/gemini/answer/18648722)

The API registry lists stable models separately from previews, and app labels can differ from API IDs. Live, TTS, image, video, embedding, and specialist Cyber releases are outside this list. [Release/deprecation registry](https://aistudio.google.com/docs/deprecations), [Model catalog](https://aistudio.google.com/docs/models)

**Vendor writing claims:** Google says Argon "follows style instructions better than any of our previous Gemini models," answers "with less hedging," and "skips clichés." Graphite's October 21 measurement found six stock phrases in Argon's test articles at 10 to 70 times the human rate (see below). For the newer models, Google says Neon writes "with well-structured responses and a natural, direct tone" and Hydrogen "sticks closely to your tone, format, and specific rules." The Helium launch post makes no direct claim about prose style.

**Product change:** On September 30, 2026, Google added skills to the Gemini app as the replacement for Gems. [Gemini release notes](https://gemini.google/release-notes/) On personal accounts for users 18 and over, Gems became read-only on November 17 and were scheduled for removal on December 17, with automatic conversion to skills. On Workspace accounts, Gems stay usable until at least March 1, 2027 (business and enterprise) or June 1, 2027 (education). [Transition guide](https://support.google.com/gemini/answer/18560919), [Workspace timeline](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/about-the-transition-to-skills) A skill can be uploaded as a `SKILL.md` file, or as a folder or `.zip` with `SKILL.md` in its main folder. [Gemini Apps Help](https://support.google.com/gemini/answer/17094296)

### Grok / SpaceXSI (formerly xAI)

| Date (2026) | Model | Scope and source |
|---|---|---|
| July 16 | Grok 4.5 | Launch for developer/agent surfaces; consumer rollout followed separately. [Launch](https://spacexsi.com/news/grok-4-5) |
| August 12 | Grok 4.6 | Initial launch in Grok Build and Cursor; API availability is documented separately. [Launch](https://spacexsi.com/news/grok-4-6), [API release notes](https://docs.grok.com/developers/release-notes) |
| September 21 | Grok 4.7 | Latest general text model as of this review; API model `grok-4.7`, launched in Grok Build and Cursor. Since October 3 it has powered Expert mode on grok.com and Fast mode for paid subscribers. [Launch](https://spacexsi.com/news/grok-4-7), [API release notes](https://docs.grok.com/developers/release-notes), [Grok changelog](https://grok.com/product/grok/changelog) |

API release notes from September 22 through December 23 list no newer general text model. In a post archived with a December 18 timestamp, Elon Musk said Grok 4.8 would be released "next week," but no release note, model ID, or model page had appeared when this review closed on December 23. [Archived post](https://elonmuskarchive.org/posts/2133743338071212488), [Models](https://docs.grok.com/developers/models)

The provider uses the name SpaceXSI (SpaceX Super Intelligence). Documentation moved to `docs.grok.com`, and the documented API host is now `api.grok.com`; the vendor's SDK changelog says `api.x.ai` keeps working. [SDK changelog](https://raw.githubusercontent.com/xai-org/xai-sdk-ts/main/CHANGELOG.md) The docs mark Chat Completions as deprecated and recommend the Responses API. [API comparison](https://docs.grok.com/developers/model-capabilities/text/comparison) Cursor was renamed Grok Build on November 30. [Announcement](https://grok.com/news/cursor-is-now-grok-build) The Grok 4.7 launch post claims better documents and presentations and makes no direct claim about prose style. Do not equate the Grok brand with a requested voice or assume every consumer surface uses the newest API model.

## Independent evidence on model tells

### Graphite, "AI Tells" (September 16, 2026) and follow-ups

Graphite compared 10,000 human-written web articles published before ChatGPT's launch with 90,000 AI-generated articles on the same topics, 10,000 from each of nine models: GPT-4.1, GPT-5, GPT-5.6 Sol, GPT-6 Astra, Claude Opus 4, Opus 4.6, Opus 5, Gemini 2.5 Pro, and Gemini 3.1 Pro. A tell is a word, phrase, or frame used at least twice as often as in the human articles. Follow-ups added Claude Opus 5.5 (October 1) and Gemini 4 Argon (October 21). [Study](https://graphite.io/research/ai-tells), [Opus 5.5 update](https://graphite.io/research/ai-tells-opus-5-5-update), [Gemini 4 Argon update](https://graphite.io/research/ai-tells-gemini-4-argon-update) No Graphite measurement of a model newer than Argon had appeared by December 23, 2026.

Findings relevant to editing:

- Each family has its own tells: 65% appeared in only one family. Between the two latest versions in each family, 55% to 72% of tells were unique to one version.
- GPT-6 Astra used corrective framing ("rather than," "not just," "not simply," "does not") about 12 times as often as human writers, up from about 3 times for GPT-4.1. Frequent Astra frames included "the ___ is not simply" (576 times the human rate), "matters because" (357x), "without requiring" (70x), "dependable" (59x), and "practical" (26x).
- Claude Opus 5 favored "less like a ___ and more like" (105x), "rather than merely" (160x), superlatives such as "single most," and "is genuinely." Opus 5.5 used "is genuinely" far less and leaned toward helper wording: "is especially helpful," "can help you," "makes it easier," and "helps you avoid" each appeared 5 to 12 times as often as in Opus 5.
- Gemini 3.1 Pro used intensifiers ("incredibly," "absolutely," "entirely," "highly") about 13 times the human rate, favored formal transitions ("furthermore," "additionally"), and almost never used contractions. "Furthermore" appeared in 45% of Gemini 4 Argon's articles, and Argon used the stock phrases "fast-paced world," "half the battle," "bridges the gap," "crystal clear," "heavy lifting," and "gold standard" at 10 to 70 times the human rate.
- Human articles averaged about 3.1 em dashes per 1,000 words. GPT-6 Astra used about one-eighth as many, Claude Opus 5 about as many, Gemini 4 Argon about 38% fewer, and Gemini 3.1 Pro and Claude Opus 5.5 almost none.
- Sentence length varied much less in AI articles, with a standard deviation of about 6 to 8 words against about 17 in human articles. Human articles used far more exclamation marks, parenthetical asides, first person, direct address, and small anecdotes.
- Mannered prose, scored by Claude Opus 5 using Anthropic's definition, ran at about 1.2 times the human score for GPT-6 Astra, 1.6 for Opus 5.5, 2.5 for Opus 5 and Gemini 3.1 Pro, and 2.9 for Gemini 4 Argon.
- In the main study, the combined frequency of older well-known tells, such as "delve" and "crucial," fell 41% to 86% from the earliest to the latest tested model in each family, while new tells took their place. Argon partly reversed this: the average strength (effect size) of those tells was 13% higher than in Gemini 3.1 Pro.

Graphite's stated limits: the corpus is web articles generated from one fixed prompt, the human articles predate ChatGPT, the mannered-prose scorer is itself a Claude model, and the results cover only the versions tested. Graphite advises against judging authorship from individual tells. This skill uses the findings as review prompts.

### Later measurements (November and December 2026)

These studies use different prompts, genres, and human baselines, so their rates cannot be compared with one another. Except for the journal article, the preprint, and the benchmark, they come from companies that sell or build writing tools, and none of those is peer reviewed.

- **Rewriting adds small words and evens out rhythm.** Zavus compared 7,554 rewrites of blog text by ten models with the originals. "For instance" appeared 2 times in the originals and 298 times in the rewrites. "Genuinely" was 12.5 times as common, and "roughly," "plenty of," and "essentially" were each about 7 times as common. Variation in sentence length (standard deviation divided by mean) fell from 0.65 to 0.59 for OpenAI models and 0.56 for Claude. Drafts written from scratch showed little difference from human text on that measure. [Study](https://zavus.ai/research/ai-writing-tells-2026/)
- **"Sound human" is a weak instruction.** Claude Sonnet 4.6 edited 1,501 dental abstracts from 2021, once with a standard instruction and once with an added request to avoid machine-sounding wording. The added request reduced the differences in word choice by only 10% to 32%. The study covers one model and one field. [Research Integrity and Peer Review](https://link.springer.com/article/10.1186/s41073-026-00269-0)
- **"Rather than" is still elevated, while some famous tells are not.** Mnemosyne compared 4,199 replies from seven models, including GPT-6.1 Sol, GPT-6 Luna, Sonnet 5.5, and Opus 5.5, with 600 human forum replies. "Rather than" was 4.3 times as frequent; Zavus found the same ratio in drafts written from scratch. "It's not X, it's Y" and "it's worth noting" were less common than in human replies. More even sentence length was a real but weak effect. [Study](https://mnemosyneresearch.com/findings/what-gives-away-ai-writing)
- **Em-dash rates depend on the model and the test.** Claude 5.5 models used almost none in several tests. In fiction, KudoNovel counted 0.87 per 1,000 words for GPT-6.1 Sol, 4.03 for Grok 4.7, and 5.02 for Gemini 4 Argon, against 8.56 in *The Great Gatsby*. A separate test of 300 short texts from Claude 5.5 models and GPT-6.2 found none. Through the API, gounslop measured GPT-6 Astra at 6.97, the opposite of Graphite's result, and ChatGPT's default model at 0.75. [KudoNovel](https://kudonovel.com/guides/should-i-stop-using-em-dashes-because-of-ai), [gounslop](https://gounslop.com/did-chatgpt-stop-using-em-dashes), [Sounday](https://sounday.ai/guides/em-dash-ai/)
- **GPT-6.2 is shorter and admits less uncertainty.** Artificial Analysis reported average answers falling from 352 to 210 words for Astra and from 337 to 223 for Sol, with far fewer headings. Its AI-judged score for admitting uncertainty fell from 96 to 24 and from 98 to 51. That score is a 1-to-100 ranking against the other tested models, not a percentage of answers, and the tests used maximum reasoning effort. [The Decoder](https://the-decoder.com/gpt-6-2-astra-and-sol-get-to-the-point-faster-but-score-lower-on-transparency-than-claude/)
- **Style identifies a provider better than a version.** In a November preprint, Claude Fable 5.2 named the correct lab for 99.8% of test texts from Anthropic, Google, and OpenAI models. It named the exact model for 10.7% of all texts, and for only one of 1,792 texts from models released in 2026. [arXiv 2611.26216](https://arxiv.org/abs/2611.26216)

### Wikipedia: Signs of AI writing (December 2026 revision)

WikiProject AI Cleanup's field guide has changed substantially since the March 2026 copy archived in this project's repository. The points below were checked at [revision 1392949432](https://en.wikipedia.org/w/index.php?title=Wikipedia:Signs_of_AI_writing&oldid=1392949432) (December 23, 2026).

New since the October 26 revision cited in v4.2:

- Promotional tone ("vibrant," "nestled," "groundbreaking") moved to "Historical indicators," dated 2023 to 2025. The guide says it "is no longer common in newer LLM output unless a user specifically asks for it." Such wording can still be weak prose.
- A new sign covers undue emphasis on being identified in primary or tertiary sources: "was identified by [source] as," "is listed in," "their professional profile lists." The guide calls it stronger when the fact is trivial or uncontested.
- A new sign covers claims that a topic "has shaped discussions" or debate about related topics. The significance section adds "forms part of the wider."
- Corrective disclaimers gained the variant "should be distinguished from."
- The source for the mid-2026 (GPT-6) vocabulary list is now tagged as possibly unreliable, and the list is marked as lacking examples. Graphite separately measured "dependable," "practical," "steady," and "matters."
- Formatting signs, such as title case, boldface, and lists, moved to a [Style subpage](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style).

Still in place from the October review:

- Em-dash overuse is a historical indicator, dated 2022 to September 2026. The section cites a July 2026 Economist analysis in which only Claude used em dashes more than professional writers; the tests above show Claude 5.5 models using almost none.
- Corrective disclaimers ("should be treated as X rather than Y," "does not establish") are dated from mid-2026, and the guide reports them as rare before the July 2026 release of GPT-5.6.
- Entries remain for vague connection wording ("associated with," "in connection with") and the reversed negative parallelism "Y rather than X." Elegant variation (synonym cycling) remains a historical indicator.
- The section on differences between LLMs says each model and version writes in its own idiolect.

The guide is written for Wikipedia edits. Its authors describe it as a set of observations and note that text showing these signs is not necessarily AI-generated. Anyone who reads the raw page source should know that, since December 17, it has contained a hidden decoy section that does not appear to ordinary readers.

### Text watermarks

A watermark is a statistical signal in word choice and is separate from the style patterns in this skill. OpenAI applies one to eligible ChatGPT and Codex output in the European Union, and API watermarking is off by default. Anthropic marks text from its current Claude models on supported platforms. The Grok API offers one that team admins can turn on. OpenAI notes that a missing watermark "does not prove human authorship," and Anthropic says its mark cannot distinguish text Claude wrote from text Claude heavily edited. This skill does not detect, add, or try to remove watermarks. [OpenAI](https://openai.com/index/eu-text-provenance/), [Anthropic explainer](https://www.anthropic.com/news/claude-text-watermark), [Anthropic supported models](https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content), [Grok API](https://docs.grok.com/developers/advanced-api-usage/watermarking)

## Editorial checks for all four families

These checks combine editorial practice with the measurements above. Apply a check only when the draft shows the problem:

- Remove assistant preambles, unsolicited follow-up offers, and process narration from an article, memo, or caption. Keep an explanation of the reasoning when the requested format needs it.
- Cut stock reassurance, praise, helper boilerplate ("can help you," "makes it easier"), motivational hooks, and forced jokes. Match the requested voice; sarcasm and empathy can be appropriate when the context earns them.
- Keep a corrective limit ("does not establish," "should be treated as") only where a reader could otherwise draw the wrong conclusion, and state it once.
- Replace rating words, intensifiers, importance flags, and tradeoff-free promises with supported details. Never invent names, numbers, quotes, citations, or lived experiences to make text seem specific.
- Check whether each citation supports its nearby claim, whether information is current, and whether uncertainty survived the rewrite. Retrieved snippets and polished summaries still need verification.
- Merge repeated claims and unnecessary headings or bullets. Keep requested lists, comparisons, and templates intact, and add structure back when a reader needs it; some current models under-format.
- Read for repeated sentence shapes, a narrow band of sentence lengths, and canned endings. Revise for meaning and flow; do not impose a sentence-length quota, an arbitrary list size, or a punctuation count.
- After a rewrite, compare it with the original. Remove small words the edit added without a reason ("for instance," "genuinely," "roughly," "essentially"), and restore the author's sentence rhythm where it was flattened.
- When a draft is very short, check for missing steps, dropped articles, unexplained abbreviations, and uncertainty that disappeared.
- State a fact and cite it instead of describing where it is listed, unless the attribution itself matters.

The skill edits language and structure. It cannot identify authorship or guarantee detector results. No new model outputs were generated for this review; the measured patterns come from the sources cited above. For future updates, verify a dated official release, record its access status, and prefer measured studies or actual drafts over impressions before adding a model-specific pattern.
