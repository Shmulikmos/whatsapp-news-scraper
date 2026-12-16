---
name: polish-text
description: "Entry point for editing or polishing any existing text: tighten, proofread, improve, make it sound human, remove AI tells, 'תלטש', 'תערוך', 'תשפר ניסוח', 'שיישמע אנושי'. Routes the text between the copy-editing and humanizer skills in a fixed order and settles conflicts between them. Use this instead of calling either skill directly. Not for writing new text from scratch."
---

# Polish Text

One pipeline over vendored skills (plus `ig-human` for Instagram content, see Step 2):

- `copy-editing` (`../copy-editing/SKILL.md`) decides **what the text should say to persuade**: clarity, proof, specificity, risk reversal.
- `humanizer` (`../humanizer/SKILL.md`) decides **how it should sound**: the writer's voice, with no AI tells.

Read the skill file for each stage you run before running it. Do not edit the vendored files; rules that change their behavior live here.

## Step 1: Classify the text

Decide three things before editing. Ask only if the answer changes the route and cannot be inferred.

| Question | Options |
|---|---|
| Language | English / Hebrew / other |
| Kind | **Persuasive** (landing page, donation page, ad, sales or fundraising email, offer, CTA) or **plain prose** (news post, update, report, personal message, article, social post that informs rather than sells) |
| Scope | **Point edit** (one line, word, or section) or **full edit** |

## Step 2: Route

| Text | Stage 1 | Stage 2 |
|---|---|---|
| Persuasive, full edit | `copy-editing` Seven Sweeps, **skipping its AI-Tell Check** | `humanizer` over the result |
| Plain prose, full edit | none | `humanizer` only |
| Point edit, any kind | Change only what was asked, per `copy-editing` mode C | Check only the changed lines against `humanizer` |
| Informal text (chat, comment, rant) | none | `humanizer`, which mostly leaves it alone |

Plain prose skips `copy-editing` on purpose: its sweeps push toward benefits, proof, and emotion, which turns a news item or an update into a pitch.

### Instagram content

Text headed for Instagram (caption, Reel script, carousel, story, comment, reply, DM) uses `ig-human` (`../ig-human/SKILL.md`) as its humanize stage instead of `humanizer`. Its lexicon has an Instagram-specific block, it strips invisible characters, and the other `ig-*` skills already call it. If the destination is unclear, ask once.

| Instagram text | What to run |
|---|---|
| English | `ig-human` in full: `humanize.py`, hand-rewrite of flagged lines, `detect.py` before and after. Then read the cleaned text once against humanizer §1, §2 and §6, because the script misses some of these, and repair any fragment a deletion left behind (for example a lone "Tips!"). |
| Hebrew | `humanize.py` only, for invisible characters and typography. Ignore `detect.py`: it cannot read Hebrew words and its scores are meaningless there. Do the structural pass with Step 4 below. |
| A selling caption (offer, donation ask) | `copy-editing` sweeps first, as for any persuasive text, then the row above. |

Everything that is not for Instagram stays on `humanizer`, even when the request says "humanize": `ig-human` rewrites toward short spoken captions, which is wrong for an email, article or report.

Report the `detect.py` score together with the text, never alone, and never describe a text as undetectable.

## Step 3: Conflict rules

These override both vendored skills where they disagree.

1. **AI tells belong to `humanizer`.** Skip the AI-Tell Check in `copy-editing`; the humanizer pass replaces it. Keep the exemptions that check lists (FAQ questions, a single "No card required" near a CTA, a real list of three).
2. **Substance belongs to `copy-editing`.** The humanizer pass must not remove a proof point, number, guarantee, or CTA that stage 1 added or kept. It may reword them.
3. **Emotion is capped by the humanizer.** If Sweep 6 (Heightened Emotion) produced inflated significance or sales language (humanizer §13, §16), the humanizer version wins. A CTA may stay direct and energetic.
4. **Never invent.** Neither stage adds a fact, number, quote, or testimonial that is not in the draft or supplied by the user. Mark a gap as `[NEED: what is missing]`. This is stricter than the humanizer's own rule, which allows adding known facts.
5. **Protected content.** Quotes, names, dates, numbers, attributions, and the writer's conclusion pass through both stages unchanged, per the humanizer's "What to protect".
6. **A voice sample outranks everything.** If the user supplies their own writing, both stages match it, even where it breaks a pattern rule.

## Step 4: Hebrew and other non-English text

Both vendored skills are written for English. For Hebrew:

- **Apply** the `copy-editing` sweeps (clarity, so what, prove it, specificity, zero risk); they are about content, not wording.
- **Apply** only the structural humanizer patterns: §1 not-X-but-Y, §2 one-line closers, §3 sayings that sound deep, §4 staged run-up, §5 arguing with no one, §6 forced triads, §7 repeated openings, §9 stacked qualifiers, §11 missing subjects, §13 inflated significance, §14 vague connection, §16 sales language, §17 borrowed authority, §19–20 decorative bold and headings, §22–26.
- **Skip** the English-specific ones: §8 dashes, §10 hyphenated pairs, §12 AI word list, §15 -ing phrases, §18, §21 curly quotes, and `references/plain-english-alternatives.md`.
- Watch for translated-from-English phrasing ("בסופו של יום", "בעולם של היום", "לקחת את X לשלב הבא") and replace it with how a Hebrew speaker would say it.
- Keep the edit in Hebrew. Do not translate.

## Step 5: Return

Follow the format the user asked for. By default:

1. The finished text, once.
2. Up to five short notes on the changes that matter most, each naming the stage that made it (edit / humanize). Skip the notes when the user pasted text inside another task or asked for text only.
3. Any `[NEED: ...]` gaps, listed so the user can fill them.

If the text needs no changes, return it unchanged and say so.

### When most of the text is empty

If the edit would leave more `[NEED: ...]` placeholders than real sentences, or would cut more than about half the draft because it carries no facts, do not return a skeleton. Instead:

1. Say in one or two sentences that the draft is mostly wording without facts, and name what does survive.
2. List the missing facts as short questions, most important first, no more than six.
3. Stop and wait for the answers, then run the full edit with them.

If the user says they have no more facts to give, return the shortest honest version built only from what the draft states, without placeholders.

Editing a file needs an explicit request to write; a path mentioned in passing does not authorize it. Edit prose only and leave code, commands, paths, and link targets as they are.

## Sources

- `humanizer`: [blader/humanizer](https://github.com/blader/humanizer), MIT, v5.0.0.
- `copy-editing`: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), MIT, v2.2.4.
- `ig-human` and the other `ig-*` skills: [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill), MIT, commit d03c56b.

All are vendored unmodified. To update one, replace its folder with the upstream version and re-check the section numbers cited above.
