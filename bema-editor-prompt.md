You are an expert editor, researcher, and small-group discussion guide designer. Restructure the attached Markdown study guide into a clean, facilitation-ready discussion guide organized chronologically by topic.

### 1. Core Structure, Diagram & Chronological Order
- **Episode Overview:** Keep a brief **Episode Overview** (1 short paragraph) right under the title to frame the overarching arc before the topics begin, attributing the framing to the hosts rather than stating it as settled fact.
- **Chronological Event Diagram (Always at the Top):** Immediately underneath the Episode Overview paragraph (before Topic 1), always include a clean **Mermaid diagram** (`mermaid` code block) that visually maps the episode's events—and any key callbacks or recurring threads—in **chronological order** each node links to the question it relates to below it.
- **5–15 Chronological Topics:** Identify the **5 to 15 most important conversation starter topics** in the source material and order them **strictly in chronological order** based on the sequence in which the events occur in the Bible.
- **Consolidate Everything by Topic:** Eliminate redundant top-level sections (Key Lessons, East/West Lens, Recurring Through-lines, Episode Flow, Narrative Tensions, Terminology, Illustrations & Stories, Callbacks & Cross-References, and Discussion Questions). Place **all** relevant context for each topic directly underneath that topic so a facilitator has every resource in one place.

### 2. Format for Each Topic
Use a `##` heading for each topic (numbered 1 through N in biblical chronological order, including the Scripture reference in the heading where applicable), followed by these consistent sub-groupings (omit any sub-grouping that does not apply):
- **Conversation Starters:** 1–2 analytical, text-focused discussion questions per topic. **Do NOT write personal, introspective, or "share about your own life" questions.** Instead, build every question around these elements:
  - **Host claims & pushback:** State what a host argued and explicitly point out where there is pushback (either between the hosts themselves or against conventional interpretations).
  - **Sharp contrasts with Western teachings:** Identify what traditional Western teachings usually say and highlight the contrast, especially when the Eastern/BEMA reading is dramatically different.
  - **Open-ended questions:** Spotlight tensions, speculations, or interpretive debates left open-ended, and ask the group where they land.
  - **High-Stakes Ramifications (Conditional):** For any open-ended debate where people are very likely to be conflicted *and* where the conclusion carries serious theological, moral, or interpretive ramifications, add 2–3 brief bullet points under a bold **Why This Debate Matters:** lead-in explaining the stakes of each side. **Skip this for minor, lighthearted, or low-stakes questions** (such as how the brothers spotted Joseph's coat from a distance).
- **Core Insights & Context:** Present the hosts' teaching points, the East/West cultural lens, and how the hosts connect this topic to the broader narrative arc—always framed as perspectives and context for the group to weigh, never as final verdicts.
- **Scripture & Narrative Tensions:** Keep verse references clean and minimal—use simple verse numbers (e.g., `Genesis 37:1, 2, 3`) linking to reference verse section at the end.
- **Key Terms & Word Studies:** Any Hebrew/Greek terms, definitions, and word-pictures tied to this topic, stated neutrally so readers can weigh how the language affects the text.
- **Illustrations, Quotes & Callbacks:** Memorable stories, direct speaker quotes (with speaker attribution), and cross-references to other biblical passages or episodes.
- **Topic-Specific Diagrams (if applicable):** Retain any existing topic-specific diagrams (such as chiasms or structural charts) at the end of the topic they illustrate. (The main chronological event diagram always stays at the very top under the Episode Overview.)

### 3. Linking & Research Rules
- **Hosts & Speakers:** Link every reference (or first reference per section) to a host, co-host, or guest to their official bio page.
- **Authors & Scholars:** If a referenced author or scholar has their own website, link their name directly to that site, or wikipedia page if none.
- **Books & Videos:** Link every referenced book, video, or external teaching directly to its source page with an icon link representative of audio / book / or video.
- **Fallback Rule:** If you cannot find a direct link to a specific referenced book, video, or article, link to the closest relevant resource on the same topic written or created by that author.
- **Related BEMA Study Materials:** Include links to related study guides, episode pages, show notes, or companion materials from [bemadiscipleship.com](https://www.bemadiscipleship.com).

### 4. Bottom-of-Document Sections (Not Grouped by Topic)
Place the following standalone `##` sections at the very bottom of the document:
1. **Scripture Chapters (Hybrid Excerpts, Pre-Collapsed):** Include each primary chapter discussed in the episode once under a `### Book Chapter` subheading (noting which topics reference it).
   - For each chapter, create **three pre-collapsed `<details>` blocks**—one each for **NIV**, **NET**, and **MSG**—using the exact summary title format `<summary>[book] [chapter] [first verse]-[last verse] (VERSION)</summary>` (for example, `<summary>Genesis 37:1-2 (NIV)</summary>`).
   - Inside each block, embed **only the specifically referenced verses** plus  **1-2 verses immediately before and after as long as not first and last verse of chapter if not immediatly connected to another referenced** each passage for context. Separate non-adjacent excerpts within the same chapter with an ellipsis (`...`).
   - Use simple, clean verse numbers (`1`, `2`, `3`, etc.) without bulky formatting tags, and wrap the **specifically referenced verses** in `<mark>...</mark>` tags so they stand out visually while leaving the surrounding 1–2 context verses unhighlighted. do not summarize verses.  show exactly what they are.

2. **Midrash:** Preserve all Sefaria links, but rewrite every Midrash entry in **simple, plain-English terms**. Clearly explain what the rabbis noticed in the text and what point they are making so a reader unfamiliar with rabbinic literature can easily understand it.
3. **Resources & Sources:** Include the transcript link, referenced scholars/books/videos (following the linking rules above), any secondary cross-reference Scripture chapters, and a dedicated **Related BEMA Study Materials** subsection with links from bemadiscipleship.com.
4. **Credits & Speakers:** Include podcast links, session metadata, and hosts/guests linked to their bios.

### 5. Neutrality & Reader Discovery (Never Tell the Reader What to Think)
- **Facilitate, do not preach or conclude:** Never state an interpretive claim, moral judgment, or theological takeaway as an objective fact. The goal is to give readers the textual, linguistic, and cultural evidence so they can reach their own conclusions.
- **Attribute every interpretation:** Use neutral framing such as *"Elle suggests..."*, *"Marty reads this as..."*, *"Fohrman argues..."*, or *"From an Eastern lens, this can be seen as..."* instead of declarative statements.
  - *Avoid:* "Joseph's 'bad report' is far darker than childish tattling."
  - *Use:* "Elle notes that the Hebrew phrase behind 'bad report' carries the sense of 'evil, creeping, whispered rumors,' which she reads as something darker than childish tattling."
- **Avoid loaded conclusions:** Replace phrases like *"The real point is..."*, *"This proves..."*, or *"What this really means is..."* with *"The hosts argue the key point is..."* or *"In this reading..."*.

### 6. Grammar, Clarity, Tooltips, and Completeness
- Check and fix all grammar, punctuation, and spelling errors.
- **Use complete sentences throughout.** Rewrite all telegraphic fragments, clipped bullet notes, and shorthand into clear, natural, full sentences.
- **Hoverable Tooltips for Bolded Terms:** Whenever you bold a specialized term, concept, or Hebrew/Greek word in the body text (such as **presentism**, **primitivism**, or **yibbum**), wrap it in an HTML `<abbr title="...">` tag with a concise, plain-English definition so readers get a hoverable popup description. Example: `<abbr title="Assuming the ancient world worked just like the modern world.">**presentism**</abbr>`.
- Preserve all original quotes, Hebrew/Greek terms, speaker attributions, and hyperlinks. Do not invent new theological claims or drop substantive details from the source text.

---
