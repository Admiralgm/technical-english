---
name: technical-english
description: ASD-STE100 53 rules and controlled dictionary for techdoc.
category: writing
version: 1.1.0
---

# ASD-STE100 Simplified Technical English (STE)

> **Source:** ASD-STE100 Issue 8 (April 2021) — the international specification for technical documentation in a controlled language. Maintained by the ASD STEMG. Free copy at https://www.asd-ste100.org/

## What is STE?

ASD-STE100 is a **controlled natural language** designed to make technical documentation clear, unambiguous, and easy to understand for non-native English speakers. Originally developed for aerospace maintenance (1986), now used across automotive, medical, defense, IT, and heavy machinery.

**Two parts:**
- **Part 1 — Writing Rules:** 53 rules in 9 sections covering grammar, style, sentence structure
- **Part 2 — Controlled Dictionary:** ~900 approved words (each with one meaning, one part of speech) + ~1,200 unapproved words with alternatives

## How to Use This Skill

### When asked to WRITE STE-compliant text

1. Load this skill to get all 53 rules + dictionary structure in context.
2. Draft the text following the Core Principles and applicable rules.
3. Use the Quick Reference table to find approved replacements for unapproved words.
4. If a word is not in the Quick Reference table, search the full dictionary in `references/ASD-STE100-ISSUE-8-full.txt` (45,338 lines, paginated — use `read_file` with offset/limit). Search with `grep` for the word in UPPERCASE to find the dictionary entry.
5. Count words per sentence: max 20 (procedures) or 25 (descriptions). Numbers, units, abbreviations, identifiers, quoted text, and hyphenated groups each count as 1 word.
6. Run through the Verification Checklist at the end of this skill.
7. Return the final text with a note confirming STE compliance.

### When asked to AUDIT/CHECK existing text for STE compliance

1. Load this skill.
2. Read the input text.
3. Check each sentence against the rules in order (Sections 1–9):
   - Section 1: Are all words approved or valid technical names/verbs?
   - Section 2: Are noun clusters ≤ 3 words?
   - Section 3: Are verbs in approved forms/tenses? Active voice? No "-ing" misuse?
   - Section 4: Short, clear sentences? No contractions? No omissions?
   - Section 5: ≤ 20 words? One instruction per sentence? Imperative form? Condition before command?
   - Section 6: ≤ 25 words? One topic per paragraph? ≤ 6 sentences per paragraph?
   - Section 7: Safety labels correct (WARNING vs CAUTION)?
   - Section 8: No semicolons? Hyphens correct? Word count rules applied?
   - Section 9: No phrasal verbs? No slang? Consistent style?
4. For each violation, cite the rule number, show the problematic text, and provide the STE-compliant alternative.
5. Return a structured report: `[Rule X.Y] "original text" → "corrected text"`.

### When asked to CONVERT non-STE text to STE

1. Load this skill.
2. Read the source text.
3. Do a first pass: replace unapproved words with approved alternatives (Quick Reference table + dictionary lookup).
4. Do a second pass: fix grammar (active voice, tenses, no "-ing", no contractions, no semicolons).
5. Do a third pass: fix structure (sentence length, noun clusters, one instruction per sentence, condition before command).
6. Do a fourth pass: fix style (consistent terminology, no phrasal verbs, no slang).
7. Run through the Verification Checklist.
8. Return the converted text with a summary of changes made.

### Dictionary lookup

The full STE dictionary is in `references/ASD-STE100-ISSUE-8-full.txt`. To look up a word:

```bash
# Find the dictionary entry for a word (e.g., "follow")
grep -n "^FOLLOW" references/ASD-STE100-ISSUE-8-full.txt
# Then read the surrounding lines for the full entry
read_file references/ASD-STE100-ISSUE-8-full.txt offset=<line_num> limit=20
```

Approved words appear in UPPERCASE in the dictionary. Unapproved words appear in lowercase with an approved alternative given.

---

## Core Principles

1. **One word = one meaning.** No synonyms. No ambiguity.
2. **Short sentences.** Max 20 words in procedures, 25 in descriptions.
3. **Active voice.** Especially in procedures. Passive only when absolutely necessary.
4. **Consistent terminology.** Use the same word for the same thing throughout.
5. **No idioms, slang, or jargon.** Use words most people will understand.
6. **American English spelling** (unless other directives specify otherwise).

---

## Part 1 — Writing Rules (53 Rules in 9 Sections)

### Section 1: Words (Rules 1.1–1.14)

**Rule 1.1 — Which words you can use**
Use only: (a) words approved in the dictionary, (b) technical names, (c) technical verbs.

**Rule 1.2 — Part of speech**
Use approved words only as the part of speech given in the dictionary.
- `test` is an approved NOUN, not a verb → "Do the leak test" ✓ / "Test the system" ✗

**Rule 1.3 — Approved meaning**
Use approved words only with their approved meanings.
- `follow` = "come after, go after" (not "obey") → "Obey the safety instructions" ✓

**Rule 1.4 — Forms of verbs and adjectives**
Use only the approved forms given in the dictionary (infinitive/imperative, present, past, past participle).

**Rule 1.5 — Technical names (20 categories)**
You can use company/project-specific nouns if they fit one of these categories:
1. Official parts information (bolt, cable, switch, engine...)
2. Vehicles and locations (aircraft, cabin, cockpit, wing...)
3. Tools and equipment (clamp, jack, wrench, gauge...)
4. Materials and consumables (fuel, oil, grease, paint...)
5. Facilities and infrastructure (hangar, airport, shop...)
6. Systems and components (pump, circuit, pedal, vent...)
7. Mathematical/scientific/engineering terms (force, torque, voltage, density...)
8. Navigation and geographic terms (altitude, heading, north...)
9. Numbers, units of measurement, time (92, kg, hour, meter...)
10. Quoted text (placards, labels, signs — "EXIT", "ON position"...)
11. Persons/groups/organizations (pilot, crew, FAA, EASA...)
12. Parts of the body (hand, skin, lung, eyes...)
13. Personal effects, food, drink (clothing, coffee, water...)
14. Medical terms (allergy, asthma, pulse, nausea...)
15. Official documents and documentation (chapter, warning, figure, manual...)
16. Environmental/operational conditions (rain, ice, humidity, wind...)
17. Colors (red, blue, green, dark brown...)
18. Damage terms (crack, corrosion, dent, scratch, fracture...)
19. Information technology and telephony (database, file, network, screen, email...)
20. Military terms (mission, patrol, bomb, checkpoint...)

**Rule 1.6 — Unapproved words as technical names**
Use an unapproved word only if it fits a technical name category.

**Rule 1.7 — Technical names as verbs — PROHIBITED**
- "Oil the surfaces" ✗ → "Apply oil to the surfaces" ✓

**Rule 1.8 — Use approved nomenclature**
If an official name exists, use it.

**Rule 1.9 — Short, easy technical names**
When no official name exists, pick something short and well-known.

**Rule 1.10 — No slang or jargon**
- "Make a sandwich with two washers" ✗ → "Install the spacer between the two washers" ✓

**Rule 1.11 — Consistent technical names**
Never use different names for the same item in the same document.

**Rule 1.12 — Technical verbs (4 categories)**
Use only if they fit one of these:
1. **Manufacturing processes:** drill, grind, mill, ream, braze, weld, rivet, anneal, plate, cast...
2. **Computer processes:** click, enter, press, type, save, delete, copy, paste, scroll, download, upload, reboot...
3. **Descriptions (only in descriptive text):** detect, emit, modulate, convert, comply with, conform to...
4. **Operational language:** airdrop, descend, land, take off, hover, navigate, fasten, switch on/off...

**Rule 1.13 — Technical verbs as nouns — PROHIBITED**
- "Give the hole 0.20-inch over-ream" ✗ → "Ream the hole 0.20 inch larger" ✓

**Rule 1.14 — Spelling**
Use American English spelling (fiber, color, center) unless other directives specify otherwise.

---

### Section 2: Noun Clusters (Rules 2.1–2.3)

**Rule 2.1 — Max 3 words in a noun cluster**
- "Runway light connection resistance calibration" ✗
- "Calibration of the resistance of the runway light connection" ✓

**Rule 2.2 — Long technical names**
Write in full first time, then use shorter name or hyphens.

**Rule 2.3 — Articles and demonstrative adjectives**
Use articles (the, a, an) before nouns. Do not omit them.
- "Turn shaft assembly" ✗ → "Turn the shaft assembly" ✓

---

### Section 3: Verbs (Rules 3.1–3.7)

**Rule 3.1 — Only dictionary verb forms**
Use only the forms listed for each verb.

**Rule 3.2 — Approved tenses only**
Permitted: infinitive, imperative, simple present, simple past, past participle (as adjective), future tense.
NOT permitted: present perfect, past perfect, progressive/continuous forms.

**Rule 3.3 — Past participle as adjective**
Permitted: "Connect the disconnected wires" ✓

**Rule 3.4 — No complex verb structures**
- "The temperature must be adjusted" ✗ → "Adjust the temperature" ✓
- "The sleeve will be adjusted" ✗ → "You will adjust the sleeve" ✓

**Rule 3.5 — "-ing" form restrictions**
Use "-ing" only as a technical name or modifier in a technical name.
- "Cleaning", "Testing", "Fault Isolation" (as titles) ✓
- "Air-conditioning system", "grinding wheel" ✓
- "When you are doing this procedure" ✗ → "When you do this procedure" ✓

**Rule 3.6 — Active voice**
Procedures: active voice ONLY. Descriptions: active voice as much as possible.
- "The circuits are connected by a switching relay" ✗ → "A switching relay connects the circuits" ✓

**Rule 3.7 — Use verbs to describe actions**
- "The ohmmeter gives an indication of 450 ohms" ✗ → "The ohmmeter shows 450 ohms" ✓

---

### Section 4: Sentences (Rules 4.1–4.4)

**Rule 4.1 — Short, clear sentences**
One topic per sentence. Break long sentences into shorter ones.

**Rule 4.2 — No word omissions or contractions**
- "Don't" ✗ → "Do not" ✓
- "Rotary switch to INPUT" ✗ → "Set the rotary switch to INPUT" ✓

**Rule 4.3 — Vertical lists for complex text**
Use colons, numbered/bulleted items, consistent formatting.

**Rule 4.4 — Connecting words and phrases**
Use "and", "but", "then", "thus", "as a result", "at the same time" to connect related ideas.

---

### Section 5: Procedural Writing (Rules 5.1–5.5)

**Rule 5.1 — Max 20 words per sentence**
Count all words including numbers, abbreviations, identifiers.

**Rule 5.2 — One instruction per sentence**
Unless two actions occur at the same time.
- "Hold the panel in its open position and install the fastener" ✓ (simultaneous)
- "Remove the four screws, then lift the cover" ✗ → two separate steps

**Rule 5.3 — Imperative (command) form**
- "The test can be continued" ✗ → "Continue the test" ✓

**Rule 5.4 — Condition before command, separated by comma**
- "Set the switch to NORMAL when the light comes on" ✗
- "When the light comes on, set the switch to NORMAL" ✓

**Rule 5.5 — Notes: information only, not instructions**
Notes must not contain imperative verbs. If a note gives an instruction, it belongs in a work step.

---

### Section 6: Descriptive Writing (Rules 6.1–6.6)

**Rule 6.1 — Give information gradually**
One topic per sentence. Build understanding step by step.

**Rule 6.2 — Key words and phrases**
Repeat key terms to connect ideas. Use connecting words for logical flow.

**Rule 6.3 — Max 25 words per sentence**
Descriptive text can be slightly longer than procedural, but still short.

**Rule 6.4 — Paragraphs for related information**
Each paragraph starts with a topic sentence.

**Rule 6.5 — One topic per paragraph**
The topic sentence tells the reader what the paragraph is about.

**Rule 6.6 — Max 6 sentences per paragraph**
If a paragraph exceeds 6 sentences, split it.

---

### Section 7: Safety Instructions (Rules 7.1–7.3)

**Rule 7.1 — Identify the risk level**
- **WARNING:** risk of injury or death
- **CAUTION:** risk of damage to objects

**Rule 7.2 — Start with a clear command or condition**
- "WARNING: DO NOT SWALLOW THE SOLVENT..."

**Rule 7.3 — Explain the specific risk**
Always tell the reader what can happen if the instruction is not obeyed.

---

### Section 8: Punctuation and Word Count (Rules 8.1–8.7)

**Rule 8.1 — No semicolons (;)**
Use two separate sentences instead.

**Rule 8.2 — Hyphens for closely related words**
- low-altitude flight, high-pressure chamber, O-ring, L-shaped bracket, de-energize

**Rule 8.3 — Parentheses usage**
Permitted for: illustration references, item identifiers, procedure steps, abbreviations, singular/plural, explanations, alternatives.

**Rule 8.4 — Colon = full stop for word count**
In vertical lists, the colon ends the first sentence. Each list item is a new sentence.

**Rule 8.5 — Parentheses text = 1 word**
Text in parentheses counts as 1 word in the sentence. Words inside parentheses form their own sentence.

**Rule 8.6 — Special word counting rules**
Each of these counts as 1 word: numbers, units of measurement, abbreviations, alphanumeric identifiers, quoted text, titles/headings/placards/labels.

**Rule 8.7 — Hyphenated words = 1 word**
- "soap-and-water solution" = 7 words total (the hyphenated group counts as 1)

---

### Section 9: Writing Practices (Rules 9.1–9.4 + GR-1 to GR-6)

**Rule 9.1 — Different constructions when word-for-word replacement fails**
If replacing unapproved words with approved ones doesn't produce good English, rewrite the sentence.

**Rule 9.2 — Correct use of approved words**
- "Wear protective clothing" ✗ (wear = "become damaged by friction") → "Use protective clothing" ✓
- "The indicator turns green" ✗ → "The color of the indicator changes to green" ✓

**Rule 9.3 — No phrasal verbs**
- "put out the fire" ✗ → "extinguish the fire" ✓
- "give off poisonous fumes" ✗ → "release poisonous fumes" ✓

**Rule 9.4 — Consistent style**
Use the same wording for the same type of step throughout a document.

**General Recommendations (not rules):**
- **GR-1:** Use "that" as a conjunction — do not omit it
- **GR-2:** Be careful with "with" — it can be ambiguous
- **GR-3:** Use pronouns carefully — replace with the noun if ambiguous
- **GR-4:** Make sure "this" clearly refers to one thing
- **GR-5:** Avoid false friends (words that look like words in your native language but have different meanings)
- **GR-6:** Avoid Latin abbreviations (e.g., i.e., e.g., etc.) — use English words

---

## Part 2 — Dictionary Structure

The dictionary has 4 columns:

| Word (part of speech) | Approved meaning / ALTERNATIVES | APPROVED EXAMPLE | Not approved example |
|---|---|---|---|
| ABRASIVE (adj) | That can remove material by friction | DUST, WHEN MIXED WITH OIL, HAS AN ABRASIVE EFFECT. | |
| main (adj) | PRIMARY (adj) | THE PRIMARY CAUSE OF VALVE FAILURE IS CONTAMINATION. | The main cause of valve failure... |

- **UPPERCASE** = approved word you can use
- **lowercase** = unapproved word — use the alternative given
- **Part of speech** in parentheses: (n), (v), (adj), (adv), (pron), (art), (prep), (conj)
- **Help** symbols give additional usage guidance (restricted meanings, context limitations, etc.)

---

## Quick Reference: Common Unapproved to Approved Replacements

| Don't use | Use instead |
|-----------|-------------|
| begin, commence | start |
| maintain (v) | keep, hold, do maintenance on |
| operable | can operate |
| acceptable | permitted |
| simultaneously | at the same time |
| following | that follow(s) |
| perform | do |
| within | in |
| certain | some |
| detect | find |
| wear (clothing) | use, put on |
| turn (change color) | change to |
| above/below (limits) | more than / less than |
| go through (temperature) | increase to |
| see (understand) | make sure that |
| help (n) | aid |
| damage (v) | cause damage to |
| build (v) | assemble |
| addition (n) | add (v) |

---

## Pitfalls

1. **Semicolons are banned.** Use two sentences or a vertical list instead.
2. **"-ing" words are almost always wrong** unless they're technical names (cleaning, testing) or modifiers (grinding wheel).
3. **Passive voice is not permitted in procedures.** Convert to active: find the agent, make it the subject.
4. **Noun clusters over 3 words are confusing.** Use prepositions (of, for, in, on) to break them up.
5. **Phrasal verbs (put out, give off, go down) are not allowed.** Use single-word verbs (extinguish, release, decrease).
6. **Word count is strict.** 20 words max for procedural sentences, 25 for descriptive. Count numbers, abbreviations, and identifiers as 1 word each.
7. **Contractions (don't, isn't, can't) are not permitted.** Write in full.
8. **Technical names cannot be used as verbs** (oil, grease, clamp, wire as verbs are all prohibited).
9. **Technical verbs cannot be used as nouns** (ream, drill, weld as nouns are prohibited).
10. **The dictionary is the law.** If a word isn't approved with the meaning you need, find the alternative or restructure the sentence.

---

## Verification Checklist

Before finalizing STE-compliant text, verify:

- [ ] All words are either in the dictionary (approved) or valid technical names/verbs
- [ ] Each approved word is used with its approved meaning and part of speech
- [ ] No semicolons
- [ ] No "-ing" forms (except approved technical names)
- [ ] No contractions
- [ ] Active voice throughout (procedures) / mostly active (descriptions)
- [ ] Sentences ≤ 20 words (procedures) or ≤ 25 words (descriptions)
- [ ] Noun clusters ≤ 3 words
- [ ] One instruction per sentence (unless simultaneous actions)
- [ ] Consistent terminology throughout
- [ ] American English spelling
- [ ] No phrasal verbs
- [ ] No slang, jargon, or idioms
- [ ] Safety instructions correctly labeled (WARNING vs CAUTION)
- [ ] Condition before command, separated by comma
