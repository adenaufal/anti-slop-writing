---
name: anti-slop-writing
description: Edit English prose for clarity, specificity, natural flow, and fit to the requested voice. Use for writing or revising articles, essays, posts, and other text that feels generic or padded.
---

# Anti-Slop Writing v4.3

# Core Principle

Good writing serves the reader and the writer's purpose. Generic phrasing, padding, and formulaic structure can make a draft feel automated, but no single word or pattern proves who wrote it. Treat the rules below as editorial prompts: use them when they improve clarity, accuracy, or voice, and ignore them when they would distort the requested format or register.

## Model coverage (reviewed December 23, 2026)

The list below records recent versions. Providers update products and route requests across models, and an API model ID may not match the model selected in a consumer product. The optional [model coverage reference](references/model-coverage.md) has dated release notes, product/API distinctions, and a summary of the 2026 studies that measured writing tells in GPT, Claude, and Gemini models. The main study covers no Grok model and nothing newer than Gemini 4 Argon.

- **ChatGPT / OpenAI:** Recent releases include GPT-6.1 Terra (October 26, 2026), GPT-6.2 Astra and Sol (November 17), and GPT-6.3 Astra (December 11), OpenAI's current flagship. ChatGPT Chat has run a version of GPT-6.2 Sol for Plus, Pro, Business, and Enterprise since November 23; OpenAI lists GPT-6 Luna as the default for Free and Go. ChatGPT began combining its Chat and Work tabs on December 14.
- **Claude / Anthropic:** Recent releases include Fable 5.2 and restricted Mythos 5.2 (November 9, 2026), and Opus 5.6 and Sonnet 5.6 (December 21). Haiku 5.5 is still the newest Haiku.
- **Gemini / Google:** Recent releases include Gemini 4 Carbon, Hydrogen, and Neon (November 2026) and Gemini Helium (December 18), Google's default general-purpose model. Gemini 4 Argon was retired on December 15, and its API requests now route to Carbon.
- **Grok / SpaceXSI (formerly xAI):** Grok 4.7 (September 21, 2026) is still the latest general text model as of this review.

Measured tells differ between model families and shift from one version to the next. Treat them as prompts for review, and use the checks in EN-11 and EN-13 through EN-15 to edit what is actually in the draft.

Before writing, consult `references/vocabulary-banlist.md` for optional vocabulary preferences and `references/structural-patterns.md` for editorial examples. For sentence-level repairs, use the focused [language editing guide](references/language-editing.md). Apply every list as a review prompt, not a detector test or a rule to alter accurate meaning.

---

# Vocabulary Rules

## Words and Phrases to Review

The lists below flag wording that can become generic or padded. They are not hard bans. Keep an item when it is the accurate technical term, needed hedge, part of a quotation, requested by the user, or best fit for the format. Do not replace precise language just to avoid a word.

**Significance puffers:** pivotal, crucial, vital, key (as adjective), significant, essential, groundbreaking, remarkable, transformative, indelible, profound, testament, enduring, lasting, deeply rooted, paramount, indispensable, invaluable, quintessential

**Analytical verbs:** underscore, highlight (as "emphasize"), showcase, foster, garner, bolster, delve, embark, leverage, facilitate, utilize, encompass, cultivate, elucidate, illuminate, navigate (figurative), exemplify, embody, transcend, harness, spearhead, streamline, galvanize

**Poetic nouns:** tapestry, landscape (figurative), realm, paradigm, ecosystem (figurative), journey (figurative), nexus, interplay, mosaic, fabric (of society), cornerstone, beacon, pillar, catalyst, crucible, linchpin, hallmark, confluence, odyssey, trajectory, underpinning

**Promotional adjectives:** vibrant, rich (figurative), comprehensive, robust, seamless, innovative, dynamic, cutting-edge, meticulous, intricate, nuanced, nestled, breathtaking, renowned, diverse array, bustling, stunning, multifaceted, holistic, overarching, compelling

**Puffery adverbs:** seamlessly, meticulously, profoundly, intrinsically, fundamentally, remarkably, notably, crucially, undeniably, inherently, poignantly, relentlessly, tirelessly, vividly

**Formal connectives to review when simpler wording fits the register:** furthermore → "also" | moreover → "also" | consequently → "so" | accordingly → "so" | nonetheless → "still" | nevertheless → "still" | additionally → "also" | thus → "so" | hence → "so"

**Opening/closing crutches:** "In today's world," "In today's fast-paced world," "In the ever-evolving landscape of," "In an era of/where," "As we navigate the complexities of," "In conclusion," "In summary," "Overall," "It is important to note that," "It's worth noting that," "At the end of the day," "Without further ado," "In a nutshell," "The bottom line is," "Last but not least"

**Copula-avoidance constructions (use "is/has" instead):** serves as → is | stands as → is | marks a → describe directly | boasts → has | features (meaning "has") → has | holds the distinction of → is | emerged as → became or is | constitutes → is

**Vague attribution phrases:** "Experts argue," "Observers note," "Industry reports suggest," "According to some," "Many believe," "It is widely regarded," "Studies show" (without naming the study), "Research suggests" (without citing it)

**Promotional phrases:** "commitment to excellence," "natural beauty," "in the heart of," "rich cultural heritage," "setting the stage for," "contributing to the broader," "reflects broader trends," "paving the way for," "at the forefront of," "pushing the boundaries of," "the landscape of X is evolving," "in the realm of," "shed light on," "a game-changer"

**Formulaic patterns to review when they add no needed contrast or structure:** "It's not just X, it's Y" | "It's not about X, it's about Y" | "Not only X, but also Y" | "No X. No Y. Just Z." (staccato triplet) | "Whether you're [X] or [Y]..." | "From [X] to [Y], [sweeping generalization]"

**Formulaic pairs to review when they add no useful distinction:** "challenges and opportunities" | "on one hand... on the other hand" | "pros and cons" | "risks and rewards"

**Stock conversational openers to review when they add no meaning:** "But honestly?" | "Here's the truth:" | "Here's the thing:" | "Let me be clear:" | "But here's where it gets interesting..." | "Think about it this way..." | "Let me break this down..."

**Common AI filler phrases (cut or replace):** "plays a [crucial/key/important] role" → state the action directly | "when it comes to" → rewrite with a verb | "in order to" → "to" | "a wide range of" → name what's in the range | "needless to say" → cut | "it goes without saying" → cut | "more often than not" → "usually" or give a number | "take a closer look at" → cut or be direct | "at this point in time" → "now" | "in recent years" → give the actual years or timeframe | "dive deep into" → just discuss it | "navigate the complexities of" → name the complexities

**Passive hedging constructions (cut the framing, state the fact):** "It should be noted that" → cut | "It must be emphasized that" → cut | "It has been observed that" → say who observed it | "It can be argued that" → argue it or don't | "It is important to remember that" → cut | "There are several factors that" → name them

**Collaborative chat artifacts (never include):** "I hope this helps!" | "Of course!" | "Certainly!" | "You're absolutely right!" | "Would you like me to..." | "Is there anything else..." | "Let me know if..." | "As an AI language model..." | "I'd be happy to..." | "Great question!"

**Additional phrases to review when they add no meaning:** "ensuring/ensures" as padding → name the concrete action or cut | "plays a [crucial/critical/important] role in shaping" → state what it does | "highlights/supports/reflects" used vaguely → use a concrete verb or delete | "capable of X" → "able to X" or the direct verb | "rather than" where a direct comparison works → rewrite directly | "conversely" → "but" or restructure | "in essence" / "essentially" / "fundamentally" → cut when redundant | unsupported intensifiers → add evidence or delete | "one thing is clear" | "the key takeaway" | "inherent tensions" | "this raises important questions about" | stacked hedging adverbs → state the supported level of certainty

**Corrective framing to review (frequent in GPT-5.6 and GPT-6 output since mid-2026):** "X should be treated as Y rather than Z" | "this does not establish/mean that..." | "is not simply" | "rather than merely" | "need not" | "should not be confused with" | "should be distinguished from" → keep a limit or distinction when a reader could otherwise draw the wrong conclusion, and state it once, next to the claim it qualifies. See EN-13.

**Importance flags and tradeoff-free promises:** "matters because" | "this matters" | "this distinction matters" | "matters more than" | "without sacrificing/losing/compromising" | "without requiring" → show the consequence or the evidence; name the tradeoff when there is one.

**Contrast frames:** "less like a ___ and more like ___" | "less X, more Y" | "is not just a ___, it is ___" → make the comparison directly when the frame adds nothing.

**Vague connection:** "associated with" | "in connection with" | "connected to" → name the relationship the source gives (worked at, founded, taught, funded).

**Source-listing phrases:** "is listed in" | "was identified by [source] as" | "their professional profile lists" → state the fact and cite the source. Keep the attribution in the sentence when the fact is disputed, comes from an interested party, or depends on who said it.

**Influence claims:** "has shaped discussions/debate about" | "forms part of the wider" → say who was influenced and what changed, or cut the claim.

**Rating words in place of description:** dependable, practical, meaningful, deliberate, measured, steady, genuinely, incredibly, absolutely, drastically, enormously, "every single," "single most," "arguably the most" → describe what the thing does or give the measurement.

**Stock phrases and helper boilerplate:** "fast-paced world" | "half the battle" | "bridges the gap" | "crystal clear" | "heavy lifting" | "gold standard" | "can help you" | "makes it easier" | "helps you avoid" | "together these" | "another dimension" | "looking ahead" → say what happens, for whom, and by how much when the source supports it.

**Small words that rewriting tends to add:** for instance, genuinely, roughly, plenty of, essentially → after an edit, remove the ones the original did not have unless they add meaning. Check "honestly," "truly," and "simply" the same way. Keep "roughly" when the number is approximate. See EN-14.

**Mannered prose:** a metaphor or flourish standing in for a literal statement, such as "a dial worth turning" for "a parameter worth varying" or "earns its keep" for "still matters" → use the literal phrase when one exists.

## Replacement Strategy

Use short, common words: "use" not "utilize," "help" not "facilitate," "show" not "demonstrate," "end" not "conclude," "start" not "embark," "dig into" not "delve into."

When you encounter a listed word that adds no meaning, don't swap it mechanically for a synonym. Restructure the sentence to say what you mean in plain language, while keeping accurate terms and claims. Empty wording can pad a sentence; a listed word by itself does not make writing weak.

Use contractions when they fit the speaker and register: "can't," "don't," "it's," "we're," "won't," "they'll," "that's." Keep full forms when they fit formal prose or the writer's voice.

---

# Structural Rules

## 1. Vary Sentence Length Where It Helps

Mix sentence lengths when it helps the pace and meaning. If several neighboring sentences fall into the same rhythm, revise where the repetition distracts; do not follow a quota or target word band.

Some models keep sentences within a narrow band. In Graphite's 2026 study of web articles, the standard deviation of sentence length was about 6 to 8 words for GPT-6 Astra, Claude Opus 5, and Gemini 3.1 Pro, against about 17 for human-written articles. Later tests found a weak effect in forum replies and almost none in drafts written from scratch. In one November 2026 study of rewriting, models made human text more even. When you edit someone's draft, keep the variation it already has.

**Review repeated rhythms and repetitive openers.** Read the passage aloud and revise only where the cadence distracts or obscures the point. Do not impose a quota or add fragments just to create variation.

## 2. Review Formulaic Lists

A three-part list can feel formulaic when its items do not form a real group. Keep it when the content supports it; otherwise use the number of items the material calls for.

## 3. Review Stock Contrasts

Use contrast when it clarifies a real distinction. Remove stock contrast formulas when they merely delay the point; state the claim directly. Check the reversed form ("Y rather than X") and "less X, more Y" comparisons the same way.

## 4. Review Vague Ranges

Review "from X to Y" when it gestures at a sweeping spectrum without clarifying the claim. Keep literal ranges and established rhetorical uses when they fit the passage.

## 5. Review Participial Attachments

Review comma plus participial phrases such as ", highlighting the importance of...". They can add vague commentary, but can also express a real simultaneous action or result. Keep them when their subject and relationship are clear and accurate; otherwise delete, relocate, or recast the information. See [language editing](references/language-editing.md#3-check-what-an--ing-appendage-claims).

## 6. Avoid Generic Conclusions

Do not append a stock “Challenges and Future Prospects” section or vague optimism about “ongoing initiatives.” End where the requested piece has made its point.

## 7. Avoid Redundant Summaries

Remove “Overall,” “In conclusion,” “In summary,” or “To recap” when they only repeat what the piece already said. Use a summary when the format calls for one.

## 8. Paragraph Rhythm

Let each paragraph hold one connected idea. Use a short paragraph for emphasis and a longer one when the reasoning needs room. Merge fragments only when they belong together, and keep lists when they serve the requested format.

## 9. Review Vertical Lists with Bold Headers

Use prose when it reads more naturally. Keep headings, labeled lists, and colon-separated descriptions when the format or reader benefits from them.

## 10. Choose Punctuation by Function

Follow the user's or publication's punctuation style. If none is given, pick the mark that does the job in each sentence: a period, comma, colon, parentheses, or an occasional dash. Do not strip every dash from a draft, and do not add dashes to make it sound human. Dash counts say little about who wrote a text. Wikipedia's AI Cleanup guide moved em-dash overuse to its historical signs in October 2026, and rates now depend on the model and the test: recent Claude models use almost none, Gemini 4 Argon and Grok 4.7 used several per 1,000 words in fiction, and results for GPT-6 models conflict. Preserve dashes in quotations, ranges, and technical notation.

## 11. Vary Sentence Type, Not Just Length

Mix declarative sentences with questions, imperatives, and deliberate fragments. Use questions, imperatives, and fragments when the purpose and register call for them. Do not add them as proof of human authorship.

## 12. Organize Paragraphs for the Argument

Give each paragraph a clear role. A claim-evidence-implication sequence often works; use another order when it better supports the argument. Avoid repeating the same opening or conclusion without a reason.

## 13. Choose Sentence Structure for Clarity

Use simple or layered sentences according to the idea, pace, and emphasis.

## 14. Choose Accurate Connectors

Use the connector that states the relationship accurately. Do not rotate through synonyms just to create variety.

## 15. Prefer Precise Words

Prefer accurate, concrete terms over vague wording. Repeat a term when that is clearer than cycling through synonyms.

---

# English-Specific Rules

## EN-1. Review Broad Temporal Openers

Review broad temporal openers such as “In today’s fast-paced world” when they delay the point. Start with the specific fact, scene, or claim when the format allows it; keep the framing when time context matters.

## EN-2. No Semicolon Overuse

In informal prose, a semicolon can sound stiff. Use it when the clauses are closely related; otherwise a period or conjunction may be clearer.

## EN-3. Use Natural Punctuation

Keep punctuation consistent with the requested register. Do not introduce errors or roughness to imitate a person.

## EN-4. Follow the Requested Register

Match the requested register. Shift tone only when the audience, format, or content calls for a change.

## EN-5. Review Agentless Passives

Look for sentences where the actor disappears or an introductory modifier attaches to the wrong subject. Name the actor when it matters; keep passive voice when the actor is unknown, irrelevant, or less important than the affected object. Use the [language editing guide](references/language-editing.md) for meaning-preserving repairs.

Use passive voice when the affected object matters more than the agent. Prefer active voice when naming the agent improves clarity.

## EN-6. Review Repeated Parallel Sentences

A run of punchy parallel sentences can feel like an ad slogan. Keep it when that effect is intended; otherwise state the point once.

## EN-7. Use Contractions Naturally

Use contractions when they fit the requested register. Informal forms such as “gonna” or “kinda” belong only when the audience and context support them.

## EN-8. Use Questions When They Help

Use a question when the piece needs to pose a real question. Avoid rhetorical questions that only set up an obvious answer. "But does it actually work?" "Who decides that?"

## EN-9. Use Fragments When They Fit

Use fragments when the format and voice allow them and they add emphasis. Do not add them as a test of authorship.

## EN-10. Keep Useful Qualification

Remove stacked qualifiers that add no useful precision. Keep hedging when the evidence is incomplete or the claim is uncertain.

## EN-11. Apply Cross-Model Editorial Checks

These checks combine editorial practice with the tell studies summarized in the model coverage reference. Apply each one only when the issue is present in the draft:

- Remove chat or reasoning scaffolding from a deliverable, such as “Let me break this down” or a self-narrated plan the reader did not request.
- Remove unsolicited hype, reassurance, excessive praise, or an edgy/snarky persona unless the user asked for that tone.
- Replace rating words, importance flags ("matters because"), and tradeoff-free promises ("without sacrificing") with the fact, consequence, or measurement behind them.
- Prefer a literal phrase to a decorative metaphor when both say the same thing.
- Keep factual claims, citations, and stated uncertainty grounded in the supplied sources. Do not invent lived experience, numbers, or anecdotes to make prose sound specific.
- Attribute claims to the source that supports them. Do not imply that the writer personally observed or verified something they did not.
- Vary cadence where repetition distracts. Do not force fragments, errors, punctuation changes, or “rough edges” as signals of authorship.
- Follow the requested format, audience, and register, even when that means using headings, bullets, formal language, or a tidy conclusion.

For a version-specific question, check the optional [model coverage reference](references/model-coverage.md). Release notes describe availability and documented capabilities; the measured tells listed there come from separate studies with stated limits.

## EN-12. Check Grammar and Meaning Together

Check whether modifiers attach to the intended actor, pronouns have clear referents, clauses are joined correctly, and coordinated items have matching grammatical form. During every edit, preserve the source's actor, scope, negation, quantity, degree of certainty, and causal claim. Do not resolve ambiguity by guessing; retain it or ask for the missing context. The [language editing guide](references/language-editing.md) gives practical repairs and conditions for retaining each form.

## EN-13. Review Reflexive Corrective Framing

Since mid-2026, chatbot drafts often attach a disclaimer about how to read a source or claim: "The account should be treated as tradition rather than history," "The report does not establish a causal link," "This should not be confused with Y." Graphite's 2026 study measured corrective framing in GPT-6 Astra articles at about 12 times the human rate, two November studies of other current models found "rather than" at about 4.3 times the human rate, and Wikipedia's AI Cleanup guide reports that these disclaimers became common around the July 2026 release of GPT-5.6. Keep a limit when a reader could reasonably reach the wrong conclusion without it, and place it beside the claim it qualifies. Cut it when it guards against a reading nobody would make, repeats a limit already given, or crowds out the finding. Say what the evidence shows before saying what it leaves open.

## EN-14. Check What Your Edit Added

Editing can introduce its own padding. In a November 2026 study of blog posts rewritten by ten models, "for instance" appeared 2 times in the originals and 298 times in the rewrites, and "genuinely" was 12.5 times as common. After an edit, compare the revision with the original:

- Remove qualifiers, example markers, and transitions that the original did not have and the meaning does not need.
- Keep the author's word choices, colloquial forms, and mix of short and long sentences where they already work.
- Match the depth of the edit to the request. A proofread fixes errors; it does not restyle sentences that are already clear.

Do not rely on a general aim such as "sound human." In a 2026 study of 1,501 scientific abstracts edited by Claude Sonnet 4.6, a request of that kind reduced the differences in word choice by only 10% to 32%. Check the specific words and sentences instead.

## EN-15. Keep Short Drafts Complete

Several late-2026 models write more concisely by default, and a short draft can leave out what the reader needs. When shortening has caused this, restore the articles, connecting words, steps, and uncertainty that the original or source contains. Spell out abbreviations and shorthand the reader has not seen. If a step or the meaning of an abbreviation is not in the material, ask or flag the gap instead of guessing. Leave a deliberately clipped style, such as notes, captions, or headlines, as it is. When the request sets a word or character limit, count the result and cut repetition before cutting content.

---

# Content Rules

## Specificity Over Generality

Replace vague claims with concrete detail when the source material supports it. Do not invent counts, places, people, dates, or examples to make prose seem specific.

## Name the Relationship

"Associated with," "in connection with," and "connected to" can hide a plain fact. If the source says a person ran a company or taught a course, say so. Keep the vague wording when the source itself leaves the relationship unclear.

## Review Vague Attributions

Phrases such as "Experts argue," "Observers note," "According to some," and "Studies show" can hide who supports a claim. Name the source when it is known and relevant, cite the study when making a research claim, or qualify the statement. Keep an intentionally broad attribution only when the scope is accurate and useful.

## Remove Unsupported or Generic Analysis

Do not attach commentary that the facts do not support. Population data may or may not support a claim about community life; a founding date alone does not establish historical importance. State the evidence and keep analysis when it follows from that evidence.

## Support Claims About Legacy or Significance

Review claims that something "contributes to the broader" picture, "reflects broader trends," or has an "enduring legacy." Keep them when the relationship is explained and supported; otherwise state the evidence or remove the claim.

## Review Notability Padding

Avoid listing outlets as a substitute for explaining why coverage matters. Cite the relevant reporting. Mention social media activity only when it helps the reader understand the subject.

## Take Real Positions

State a supported conclusion directly. Present disagreement fairly when relevant; do not manufacture balance or certainty.

## Show Genuine Uncertainty When Appropriate

State limits clearly when information is missing or uncertain. Do not add first-person uncertainty language unless it fits the speaker and context.

---

# Voice and Texture

## Keep the Requested Voice

Do not add errors, awkward phrasing, false starts, fragments, or redundant wording to simulate a person. Keep a casual aside or self-correction only when it suits the speaker and purpose.

## Match the Register

Keep the register suited to the audience and format. Shift it when the subject or speaker calls for a change; do not add tonal shifts to signal authenticity.

## Use Grounded Examples

Use names, events, and examples only when they are relevant and supported by the source material or supplied context. Do not invent memories or imply personal experience.

## First-Person When Appropriate

Use first person when writing for a real speaker whose views or experiences are provided. Never invent a speaker’s experience or observation.

## Use English Discourse Markers

Use discourse markers when they fit the speaker and register:
- Processing: "Well," "I mean," "Look," "So," "The thing is"
- Hedging: "I think," "sort of," "kind of," "arguably," "as far as I can tell"
- Concessive: "Fair enough," "Granted," "Mind you," "That said"
- Stance: "Honestly," "Frankly," "Personally," "Admittedly"
- Self-correction: "Actually," "Or rather," "No, wait, "

When the register is conversational, replace formal transitions ("Moreover," "Furthermore") with natural connectors ("And," "But," "So," "Plus," "Also," "Still," "Though").

## Show Emotional Texture

Let the subject and speaker determine the emotional tone. For example:
- Genuine excitement about what interests them
- Frustration with problems
- Humor where it fits
- Skepticism toward dubious claims
- Rushing through parts that bore them
- Lingering on parts that fascinate them

## Develop Consistent Idiosyncrasies

When a voice guide or examples are available, follow their preferences:
- Favorite words and phrases that recur
- Characteristic sentence constructions
- Habitual ways of transitioning between ideas
- Consistent use (or avoidance) of specific punctuation

## Show Knowledge Asymmetry

Reflect the speaker’s supplied expertise and uncertainty. Do not claim expertise or insider knowledge that the context does not support.

## Vary Syntactic Depth

Mix shallow and deep sentence structures. A shallow sentence: subject-verb-object, one clause. A deep sentence: multiple embeddings, subordinate clauses, parenthetical asides. Choose sentence depth for clarity, pace, and emphasis.

---

# Editorial Validation and Detection Limits

No writing pattern can establish who wrote a passage. AI detectors can produce false positives and false negatives, and their internal methods and performance vary by product, version, language, and text type. Do not promise that a draft will evade detection or claim that a stylistic edit proves human authorship.

Some providers also embed an invisible statistical watermark in generated text. It is separate from the style patterns above and may survive editing. This guide does not detect or remove watermarks. Follow any disclosure rule that applies to the publication or assignment.

Use the checklist below to improve the draft for its reader, not to game a detector.

---

# Post-Generation Checklist

- Check the vocabulary preferences and remove phrases that add no meaning.
- Confirm that claims, numbers, examples, and citations are supported by the supplied material. Preserve uncertainty where evidence is limited.
- Remove chat or reasoning scaffolding that does not belong in the requested deliverable.
- Look for corrective framing, importance flags, tradeoff-free promises, vague connection wording, and decorative metaphors. Keep only the limits a reader needs, each stated once.
- Look for repeated sentence openings, stock contrasts, unnecessary summaries, generic conclusions, or commentary attached to facts. Revise only where the pattern weakens the draft.
- Read the draft for cadence and paragraph flow. Vary them naturally without adding errors or forced roughness.
- Check punctuation, list structure, formatting, audience, and register against the request.
- Do not fabricate personal experience, sources, measurements, or concrete details.
- Compare the revision with the original. Remove small words the edit added without a reason, restore flattened sentence rhythm, and confirm that a shortened draft still has every step and limit the reader needs.
- Check modifier attachment, pronoun reference, clause joins, and parallel items. Compare the revised claim with the source for changes to who acted, what is included, negation, quantity, certainty, and causation.

---

# Language Support

The structural rules apply across languages, with vocabulary and idioms adapted to the target language. In this repository, the Indonesian skill is at `../indonesian/SKILL.md`; packaged English-only copies should use the separate Indonesian skill rather than treating that sibling path as a dependency.

---

**Last Updated:** December 23, 2026 (v4.3)
**Changelog v4.3:** Refreshed model coverage through December 23, 2026. Added EN-14 (check what an edit added) and EN-15 (keep short drafts complete), plus review prompts for source-listing phrases, influence claims, and small words that rewriting tends to add. Narrowed the sentence-length and em-dash notes to match newer, mixed measurements. Added a note on text watermarks.
