# Chronological, Inline-Structured Study Guides — Plan & Specification

## Goal Description

Across all 205 episode study guides in `Session 1`–`Session 5`, content is currently split across 10–14 separate thematic buckets (`Key Lessons`, `East/West Lens`, `Recurring Through-lines`, `Narrative Tensions`, `Chiasms & Structure`, `Passages Walked Through`, `Terminology`, `Illustrations & Stories`, `References & Resources`, `Callbacks & Foreshadowing`, `Other Talking Points`, plus sometimes `Episode Flow`). This causes two core problems:

1. **Fragmented reading flow:** Points that Marty, Brent, and guests develop together in one part of a conversation are torn apart across the document, making it hard to follow along with an episode.
2. **Heavy duplication:** A single teaching moment (for example, Joseph's *ketonet passim* / second coat / *bechor* status in [1-15-into-the-pit.md](./Session%201/1-15-into-the-pit.md)) is repeated up to 7–8 times across `Key Lessons`, `Recurring Through-lines`, `Episode Flow`, `Narrative Tensions`, `Terminology`, `Illustrations & Stories`, and `References`. Additionally, 16 guides (13 in Session 1, 2 in Session 2, 1 in Session 3) lack an `Episode Flow` section altogether.

This plan establishes a **chronological, single-source-of-truth study guide specification** where every teaching beat, Scripture passage, Hebrew/Greek term, narrative tension, East/West lens shift, illustration, diagram, callback, and resource citation is kept **together and in the exact order of the transcript**, followed only by compact non-duplicative footer sections (`Recurring Through-lines`, `Midrash` where applicable, `Discussion Questions`, and `Sources & References`). We will prove and refine this format on **3 representative pilot guides** first, then roll it out across the remaining 202 guides once approved.

---

## Structural Shift & Section Consolidation

The following sections will **no longer exist as standalone top-level sections** in episode study guides; their contents will live **inline** inside the chronological `## Conversation Flow` segment where the hosts discuss them:
- `Key Lessons`
- `East/West Lens`
- `Narrative Tensions`
- `Chiasms & Structure` (Mermaid diagrams move inline to the exact beat where the structure is unpacked)
- `Passages Walked Through`
- `Terminology`
- `Illustrations & Stories`
- `Callbacks & Foreshadowing`
- `Other Talking Points`

Only four compact sections remain after `## Conversation Flow`:
1. `## Recurring Through-lines` (compact 1-line motif index preserving exact motif names for [readme.md](./readme.md) and `Session N/README.md`)
2. `## Midrash` (external Sefaria commentary, retained only on episodes that have it)
3. `## Discussion Questions` (referencing the flow without re-teaching)
4. `## Sources & References` (compact links to transcript, NIV passages, and named books/resources)

*(A repository-wide scan confirmed zero `#section` anchor links from [readme.md](./readme.md), `Session */README.md`, or [Books Reference In The Podcast.md](./Books%20Reference%20In%20The%20Podcast.md) into episode guide headings. All 205 guides also have verified matching files in `Transcripts/`.)*

---

## Canonical Study Guide Specification

Every episode study guide will follow this unified architecture, ordered directly from the episode's `Transcripts/*.md` file:

```mermaid
flowchart TD
    H["Header & Metadata<br/>Title, Episode/Session, Transcript link, Speakers, Book/Passages, At a Glance"]
    CF["## Conversation Flow<br/>Chronological ### 1..N sections matching transcript order"]
    B1["Each ### Segment keeps inline:<br/>• Passage & Key Teaching + Host Quotes<br/>• Terms (Hebrew/Greek)<br/>• Narrative Tensions & Resolutions<br/>• East/West Lens Notes<br/>• Illustrations, Callbacks & Diagrams"]
    TR["## Recurring Through-lines<br/>Compact motif links (explicit/implied + 1-line advance)"]
    M["## Midrash (when present)<br/>External Sefaria commentary"]
    DQ["## Discussion Questions<br/>5–7 group questions"]
    SR["## Sources & References<br/>Transcript, NIV links, cited books/resources"]

    H --> CF --> B1 --> TR --> M --> DQ --> SR
```

### Design Rules for `## Conversation Flow`
1. **Strict Transcript Chronology:** Numbered `### 1. <Segment Title>`, `### 2. <Segment Title>`, ... sections follow the exact sequence of `## Podcast Discussion` in the source transcript. No jumping ahead or backward.
2. **Everything in One Place (Zero Duplication):** When a segment covers a passage, term, tension, illustration, East/West lens shift, or chiasm, it is explained **once** inside that `###` segment using clean, consistent inline markers:
   - **Passage:** `**Passage:** [Genesis 37:1–4](...)` (omitted in non-textual beats like housekeeping or review).
   - **Core teaching & quotes:** Concise prose/bullets capturing the hosts' actual progression and quotes (`Marty: *"..."*`).
   - **Inline structured callouts** (only included when present in that beat—never empty placeholders):
     - `- **Term — *<word>* (<script>):** <meaning & host quote>`
     - `- **Tension (`<tag>`):** *<surface problem>* — <resolution or `Open — dance with it`>`
     - `- **East/West Lens (*<category>*):** <contrast & takeaway>`
     - `- **Illustration — <name>:** <story/analogy>`
     - `- **Callback / Resource:** <link to earlier episode or cited book/teacher>`
     - Embedded `mermaid` code block right inside the segment when the hosts unpack a chiasm or structural map.
3. **Preserving 100% of Original Signal:** Nothing from the transcripts or existing guides is dropped—every Hebrew/Greek term, Narrative Tension, East/West Lens tag, illustration, callback, and resource citation moves into its chronological home.
4. **Compact End Sections:**
   - `## Recurring Through-lines`: Keeps the exact motif names from the cross-session registry in [readme.md](./readme.md) with `(explicit)` / `(implied)` tag and a single concise clause showing how this episode advances the motif (plus a brief pointer to the segment number, e.g., `*(Segment 4)*`).
   - `## Midrash`: Kept at the end since it comes from Sefaria rather than the transcript.
   - `## Discussion Questions`: Focused group prompts referencing the episode's flow.
   - `## Sources & References`: Compact bulleted list of the transcript, NIV passages, and named books/teachers/links (no redundant explanations).

### Example Transformation (Segment 3 of `1-15-into-the-pit.md`)

```markdown
### 3. The "Second Coat" and the *Beit Av*

**Passage:** [Genesis 37:3–4](https://www.biblegateway.com/passage/?search=Genesis%2037%3A3-4&version=NIV)

Jacob loves Joseph most and gives him a special garment, detonating the brothers' hatred.

- **Term — *ketonet passim* (כתנת פסים):** A long-sleeved leisure undergarment reaching "to his palms," not a multicolored work coat. Elle: *"it's not the coat with long sleeves that a priest would get... It's a garment for more leisure... going to his palms."* *(Archaeology note via Egyptian depictions of Canaanite garments.)*
- **Tension (`unstated-cultural-assumption`):** *Why does a nice coat make the brothers hate him—and how can Joseph be *bechor* when he isn't the eldest?* Crediting **Rabbi David Fohrman (Aleph Beta)**, Marty notes the real issue isn't the fabric—every son received a coat from the household—it's that Joseph received a **second** coat, marking him as *bechor* ("chosen," double portion). Elle: *"Yosef is the firstborn. He is the bechor, but he's the bechor of Rachel... Yaakov is ignoring Leah's supremacy as the first wife."*
- **Term — *beit av* (בית אב) & *mishpachah* (משפחה):** The "house of the father" and extended family/community responsible for everyone's clothing and survival.
- **East/West Lens (*Community vs. individual* & *Avoiding presentism/primitivism*):** Correcting the Western assumption that "the man provides everything," Marty and Elle emphasize that the *beit av* is a shared community of belonging in which women were active daily providers—not a modern nuclear household and not a primitive caricature.
- **Illustration — The "bedazzled jacket" / swagger:** Marty and Brent joke about Joseph flaunting a *"bedazzled jacket"* while Elle keeps pulling them back to *"fancy undergarment."*
```

---

## Rollout Phases

### Phase 1: Pilot Rewrite (3 Representative Episodes)

Before touching all 205 guides, validate the new format on **3 diverse pilot guides**:

1. **[1-01-trust-the-story.md](./Session%201/1-01-trust-the-story.md)** (source: [1-1-trust-the-story.md](./Transcripts/1-1-trust-the-story.md))
   - Currently lacks `Episode Flow`; includes Mermaid chiasm, Hebrew terms, 6 `Narrative Tensions`, 6 `East/West Lens` points, 6 `Illustrations`, 5 `References`, and 4 `Midrash` entries.
   - Planned segments:
     1. Opening Disclaimers, Episode 0/-1 Context & Rob Bell Citation
     2. Genesis 1:1–2 — *Elohim*, *Tohu va'vohu*, and the Hovering *Ruach*
     3. Reading Genesis 1:1–2:3 & Poetic Cadence (Refrains, Evening & Morning, Numbers 3 & 7)
     4. Poetry vs. Science Lab Report (*Who/Why* over *How/What*, Light & Days Before the Sun)
     5. The Chiasm of Genesis 1 — Separating, Filling, and the Center Treasure (*Moadim*) *(inline Mermaid diagram)*
     6. Day 6 & Humanity Set Apart — *Tov Meod* and Dynamic Potential (Not Static Perfection)
     7. Day 7, *Shalom*, and Sabbath as Resistance to Brick-Count Worth
     8. "Trust the Story" — Starting at Genesis 1 and Living from Abundance

2. **[1-15-into-the-pit.md](./Session%201/1-15-into-the-pit.md)** (source: [1-15-into-the-pit.md](./Transcripts/1-15-into-the-pit.md))
   - Currently has `Episode Flow` buried mid-doc plus 10 overlapping buckets with heavy duplication, a guest host (Elle Grover Fricks), 4 Genesis chapters, 11 `Narrative Tensions`, 12 Hebrew terms, and `Midrash`.
   - Planned segments:
     1. Patriarchs Review — From Abraham and Isaac into Jacob's Unresolved Legacy
     2. Genesis 37:1–2 — Split-Family Dynamics (*Toldot*) and the "Bad Report"
     3. Genesis 37:3–4 — The "Second Coat" (*Ketonet Passim*), *Bechor*, and the *Beit Av*
     4. Genesis 37:5–11 — Joseph's Dreams (*Aduma*) and Brotherly Hatred
     5. Genesis 37:12–20 — Sent to Shechem, the Plot to Kill, and Leaving Hebron
     6. Genesis 37:21–36 — Reuben, Judah, the Sale, and the Bloody Robe
     7. Genesis 38:1–11 — Judah, Tamar, and Levirate Marriage (*Yibbum*)
     8. Genesis 38:12–26 — Tamar's Pledge, *"Recognize These"* (*Nakar*), and Judah's Confession
     9. Genesis 39:1–23 — Potiphar's House (*Saris*), False Accusation, and "Light in Dark Places"
     10. Genesis 40 & Closing — The Cupbearer, the Baker, and Breaking the *Nakar* Cycle

3. **[5-191-session-5-intro.md](./Session%205/5-191-session-5-intro.md)** (source: [5-191-session-5-intro.md](./Transcripts/5-191-session-5-intro.md))
   - Intro/Review/Housekeeping archetype (`Other Talking Points`, support/community announcements, whole-Bible short review flowchart, no `Midrash`).
   - Planned segments:
     1. Start at the Beginning & Don't Skip Session 2
     2. What Session 5 Covers — "Where Are We Today and How Did We Get Here?"
     3. Ministry Support, Brent Full-Time, and Website Engagement
     4. Setting Up the Short Review — Framework vs. House
     5. Torah (Partnership) & History (Redemption Cycle and God's Patience)
     6. Wisdom (Tools), Prophets (Warning, Woes, and Hope), and the Remnant
     7. The Silent Years — Synagogue, Hellenism, and Five Responses
     8. The Gospels (Story in Flesh), Acts (Epilogue), Letters & Revelation (Text to Context) *(inline Mermaid summary flowchart)*
     9. Long Review vs. Short Review & Roger's Timeline

### Phase 2: Full Corpus Rollout & Documentation Sync (After Pilot Approval)
1. Update [readme.md](./readme.md) ("How to use this folder") to document the new chronological inline guide layout.
2. Batch-migrate the remaining **202 guides** across `Session 1` (31 remaining), `Session 2` (40), `Session 3` (61), `Session 4` (57), and `Session 5` (13 remaining), session by session, pairing each guide with its source transcript in `Transcripts/`.
3. Leave `Sexual Ethics Discussion/` (topical synthesis essays, not episode guides) untouched.

---

## Verification Plan

### Automated Verification
1. **Transcript Order & Coverage Audit Script (Python):**
   - Verify every `### N.` segment in `## Conversation Flow` maps monotonically to increasing line numbers in the paired `Transcripts/*.md` file.
   - Diff extracted entities (Hebrew/Greek terms, Scripture citations, Narrative Tension quotes, named books/teachers, Midrash links, and Recurring Through-line motif names) between original and rewritten guides to confirm 100% content preservation and zero dropped motifs.
2. **Structural & Anti-Duplication Linter:**
   - Assert every guide uses only the canonical top-level headings (`## Conversation Flow`, `## Recurring Through-lines`, optional `## Midrash`, `## Discussion Questions`, `## Sources & References`) and contains none of the legacy fragmented bucket headings.
   - Validate all relative markdown links and Mermaid code blocks.

### Manual Verification
- Review the 3 pilot guides side-by-side with their source transcripts to confirm natural chronological flow, zero repetition across sections, and clear readability for a study group facilitator before migrating the remaining 202 guides.
