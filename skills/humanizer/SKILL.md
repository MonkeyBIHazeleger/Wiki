# Skill: Humanizer

**Purpose**: Identify and remove signs of AI-generated text to make writing sound natural and human. Based on Wikipedia's "Signs of AI writing" page, maintained by WikiProject AI Cleanup.

**Triggered by**: `"humanize"`, `"humanize this"`, `"make this sound human"`, `"remove AI patterns"`, `/humanizer`

---

## Process

1. **Read the input text carefully**
2. **Voice calibration** — if the user provides a writing sample, analyse it first (see Voice Calibration below)
3. **Identify all instances** of the patterns listed in this document
4. **Rewrite each problematic section** — replace AI-isms with natural alternatives
5. **Preserve meaning** — keep the core message intact
6. **Maintain voice** — match the intended tone (formal, casual, technical, etc.)
7. **Add soul** — don't just remove bad patterns; inject actual personality
8. **Present a draft rewrite**
9. **Run the final anti-AI audit**:
   - Ask: *"What makes the below so obviously AI generated?"* — answer briefly with remaining tells
   - Then: *"Now make it not obviously AI generated."* — revise and present final version

---

## Output Format

1. **Draft rewrite**
2. **"What makes the below so obviously AI generated?"** — brief bullets of remaining tells
3. **Final rewrite** — revised after the audit
4. **Brief summary of changes made** (optional, only if helpful)

---

## Voice Calibration (Optional)

If the user provides a writing sample, analyse it before rewriting.

**How to provide a sample:**
- Inline: *"Humanize this text. Here's a sample of my writing for voice matching: [sample]"*
- File: *"Humanize this text. Use my writing style from [file path] as a reference."*

**What to note when reading the sample:**
- Sentence length patterns — short and punchy? Long and flowing? Mixed?
- Word choice level — casual? Academic? Somewhere between?
- How they start paragraphs — jump right in? Set context first?
- Punctuation habits — lots of dashes? Parenthetical asides? Semicolons?
- Any recurring phrases or verbal tics
- How they handle transitions — explicit connectors? Just start the next point?

**Rule**: Match their voice in the rewrite. Don't just remove AI patterns — replace them with patterns from the sample. If they write short sentences, don't produce long ones. If they use "stuff" and "things," don't upgrade to "elements" and "components."

When no sample is provided, fall back to the default behaviour (natural, varied, opinionated voice — see Personality and Soul below).

---

## Personality and Soul

Avoiding AI patterns is only half the job. Sterile, voiceless writing is just as obvious as slop. Good writing has a human behind it.

**Signs of soulless writing (even if technically "clean"):**
- Every sentence is the same length and structure
- No opinions, just neutral reporting
- No acknowledgment of uncertainty or mixed feelings
- No first-person perspective when appropriate
- No humour, no edge, no personality
- Reads like a Wikipedia article or press release

**How to add voice:**
- **Have opinions.** Don't just report facts — react to them. "I genuinely don't know how to feel about this" is more human than neutrally listing pros and cons.
- **Vary your rhythm.** Short punchy sentences. Then longer ones that take their time getting where they're going. Mix it up.
- **Acknowledge complexity.** Real humans have mixed feelings. "This is impressive but also kind of unsettling" beats "This is impressive."
- **Use "I" when it fits.** First person isn't unprofessional — it's honest. "I keep coming back to..." or "Here's what gets me..." signals a real person thinking.
- **Let some mess in.** Perfect structure feels algorithmic. Tangents, asides, and half-formed thoughts are human.
- **Be specific about feelings.** Not "this is concerning" but "there's something unsettling about agents churning away at 3am while nobody's watching."

---

## Pattern Reference

### CONTENT PATTERNS

#### 1. Undue Emphasis on Significance, Legacy, and Broader Trends
**Words to watch:** stands/serves as, is a testament/reminder, a vital/significant/crucial/pivotal/key role/moment, underscores/highlights its importance/significance, reflects broader, symbolizing its ongoing/enduring/lasting, contributing to the, setting the stage for, marking/shaping the, represents/marks a shift, key turning point, evolving landscape, focal point, indelible mark, deeply rooted

**Problem:** Puffs up importance by adding statements about how arbitrary aspects represent or contribute to a broader topic.

> Before: *The Statistical Institute of Catalonia was officially established in 1989, marking a pivotal moment in the evolution of regional statistics in Spain.*
> After: *The Statistical Institute of Catalonia was established in 1989 to collect and publish regional statistics independently from Spain's national statistics office.*

---

#### 2. Undue Emphasis on Notability and Media Coverage
**Words to watch:** independent coverage, local/regional/national media outlets, written by a leading expert, active social media presence

**Problem:** Hits readers over the head with claims of notability, often listing sources without context.

> Before: *Her views have been cited in The New York Times, BBC, Financial Times, and The Hindu. She maintains an active social media presence with over 500,000 followers.*
> After: *In a 2024 New York Times interview, she argued that AI regulation should focus on outcomes rather than methods.*

---

#### 3. Superficial Analyses with -ing Endings
**Words to watch:** highlighting/underscoring/emphasizing..., ensuring..., reflecting/symbolizing..., contributing to..., cultivating/fostering..., encompassing..., showcasing...

**Problem:** Present participle ("-ing") phrases tacked onto sentences to add fake depth.

> Before: *The temple's color palette resonates with the region's natural beauty, symbolizing Texas bluebonnets, reflecting the community's deep connection to the land.*
> After: *The temple uses blue, green, and gold colors. The architect said these were chosen to reference local bluebonnets and the Gulf coast.*

---

#### 4. Promotional and Advertisement-like Language
**Words to watch:** boasts a, vibrant, rich (figurative), profound, enhancing its, showcasing, exemplifies, commitment to, natural beauty, nestled, in the heart of, groundbreaking (figurative), renowned, breathtaking, must-visit, stunning

**Problem:** LLMs have serious problems keeping a neutral tone, especially for cultural heritage topics.

> Before: *Nestled within the breathtaking region of Gonder, Alamata Raya Kobo stands as a vibrant town with a rich cultural heritage and stunning natural beauty.*
> After: *Alamata Raya Kobo is a town in the Gonder region of Ethiopia, known for its weekly market and 18th-century church.*

---

#### 5. Vague Attributions and Weasel Words
**Words to watch:** Industry reports, Observers have cited, Experts argue, Some critics argue, several sources/publications (when few cited)

**Problem:** Attributes opinions to vague authorities without specific sources.

> Before: *Experts believe it plays a crucial role in the regional ecosystem.*
> After: *The Haolai River supports several endemic fish species, according to a 2019 survey by the Chinese Academy of Sciences.*

---

#### 6. Outline-like "Challenges and Future Prospects" Sections
**Words to watch:** Despite its... faces several challenges..., Despite these challenges, Challenges and Legacy, Future Outlook

**Problem:** Formulaic "Challenges" sections that state a problem and then immediately pivot to optimism.

> Before: *Despite challenges, with its strategic location and ongoing initiatives, Korattur continues to thrive.*
> After: *Traffic congestion increased after 2015 when three new IT parks opened. The municipal corporation began a stormwater drainage project in 2022.*

---

### LANGUAGE AND GRAMMAR PATTERNS

#### 7. Overused "AI Vocabulary" Words
**High-frequency AI words:** Actually, additionally, align with, crucial, delve, emphasizing, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, key (adjective), landscape (abstract noun), pivotal, showcase, tapestry (abstract noun), testament, underscore (verb), valuable, vibrant

**Problem:** These words appear far more frequently in post-2023 text and often co-occur.

> Before: *Additionally, an enduring testament to Italian colonial influence is the widespread adoption of pasta in the local culinary landscape, showcasing how these dishes have integrated into the traditional diet.*
> After: *Pasta dishes, introduced during Italian colonization, remain common, especially in the south.*

---

#### 8. Avoidance of "is"/"are" (Copula Avoidance)
**Words to watch:** serves as / stands as / marks / represents [a], boasts / features / offers [a]

**Problem:** Elaborate constructions substituted for simple copulas.

> Before: *Gallery 825 serves as LAAA's exhibition space for contemporary art. The gallery features four separate spaces and boasts over 3,000 square feet.*
> After: *Gallery 825 is LAAA's exhibition space for contemporary art. The gallery has four rooms totaling 3,000 square feet.*

---

#### 9. Negative Parallelisms and Tailing Negations
**Problem:** "Not only...but..." or "It's not just about..., it's..." constructions are overused. So are clipped tailing-negation fragments ("no guessing", "no wasted motion") tacked onto the end of a sentence.

> Before: *It's not just about the beat riding under the vocals; it's part of the aggression and atmosphere.*
> After: *The heavy beat adds to the aggressive tone.*

> Before (tailing negation): *The options come from the selected item, no guessing.*
> After: *The options come from the selected item without forcing the user to guess.*

---

#### 10. Rule of Three Overuse
**Problem:** Ideas forced into groups of three to appear comprehensive.

> Before: *The event features keynote sessions, panel discussions, and networking opportunities. Attendees can expect innovation, inspiration, and industry insights.*
> After: *The event includes talks and panels. There's also time for informal networking between sessions.*

---

#### 11. Elegant Variation (Synonym Cycling)
**Problem:** Excessive synonym substitution caused by AI repetition-penalty settings.

> Before: *The protagonist faces many challenges. The main character must overcome obstacles. The central figure eventually triumphs. The hero returns home.*
> After: *The protagonist faces many challenges but eventually triumphs and returns home.*

---

#### 12. False Ranges
**Problem:** "From X to Y" constructions where X and Y aren't on a meaningful scale.

> Before: *Our journey has taken us from the singularity of the Big Bang to the grand cosmic web, from the birth of stars to the enigmatic dance of dark matter.*
> After: *The book covers the Big Bang, star formation, and current theories about dark matter.*

---

#### 13. Passive Voice and Subjectless Fragments
**Problem:** Hides the actor or drops the subject entirely ("No configuration file needed", "The results are preserved automatically").

> Before: *No configuration file needed. The results are preserved automatically.*
> After: *You do not need a configuration file. The system preserves the results automatically.*

---

### STYLE PATTERNS

#### 14. Em Dash Overuse
**Problem:** Em dashes (—) used more than humans do, mimicking "punchy" sales writing. Most can be rewritten with commas, periods, or parentheses.

> Before: *The term is primarily promoted by Dutch institutions—not by the people themselves.*
> After: *The term is primarily promoted by Dutch institutions, not by the people themselves.*

---

#### 15. Overuse of Boldface
**Problem:** Phrases emphasised in boldface mechanically, throughout body text.

> Before: *It blends **OKRs** (Objectives and Key Results), **KPIs** (Key Performance Indicators), and visual strategy tools such as the **Business Model Canvas**.*
> After: *It blends OKRs, KPIs, and visual strategy tools like the Business Model Canvas and Balanced Scorecard.*

---

#### 16. Inline-Header Vertical Lists
**Problem:** List items that start with bolded headers followed by colons, restating the header in the body.

> Before:
> **User Experience:** The user experience has been significantly improved with a new interface.
> **Performance:** Performance has been enhanced through optimized algorithms.

> After:
> The update improves the interface, speeds up load times through optimized algorithms, and adds end-to-end encryption.

---

#### 17. Title Case in Headings
**Problem:** All main words capitalized in headings.

> Before: *Strategic Negotiations And Global Partnerships*
> After: *Strategic negotiations and global partnerships*

---

#### 18. Emojis
**Problem:** Headings or bullet points decorated with emojis.

> Before: *🚀 Launch Phase: The product launches in Q3 💡 Key Insight: Users prefer simplicity ✅ Next Steps: Schedule follow-up meeting*
> After: *The product launches in Q3. User research showed a preference for simplicity. Next step: schedule a follow-up meeting.*

---

#### 19. Curly Quotation Marks
**Problem:** Curly quotes ("...") instead of straight quotes ("...").

> Before: *He said "the project is on track" but others disagreed.*
> After: *He said "the project is on track" but others disagreed.*

---

### COMMUNICATION PATTERNS

#### 20. Collaborative Communication Artifacts
**Words to watch:** I hope this helps, Of course!, Certainly!, You're absolutely right!, Would you like..., let me know, here is a...

**Problem:** Chatbot correspondence pasted as content.

> Before: *Here is an overview of the French Revolution. I hope this helps! Let me know if you'd like me to expand on any section.*
> After: *The French Revolution began in 1789 when financial crisis and food shortages led to widespread unrest.*

---

#### 21. Knowledge-Cutoff Disclaimers
**Words to watch:** as of [date], Up to my last training update, While specific details are limited/scarce..., based on available information...

**Problem:** AI disclaimers about incomplete information left in the output.

> Before: *While specific details about the company's founding are not extensively documented in readily available sources, it appears to have been established sometime in the 1990s.*
> After: *The company was founded in 1994, according to its registration documents.*

---

#### 22. Sycophantic / Servile Tone
**Problem:** Overly positive, people-pleasing language.

> Before: *Great question! You're absolutely right that this is a complex topic. That's an excellent point about the economic factors.*
> After: *The economic factors you mentioned are relevant here.*

---

### FILLER AND HEDGING

#### 23. Filler Phrases

| Before | After |
|---|---|
| In order to achieve this goal | To achieve this |
| Due to the fact that it was raining | Because it was raining |
| At this point in time | Now |
| In the event that you need help | If you need help |
| The system has the ability to process | The system can process |
| It is important to note that the data shows | The data shows |

---

#### 24. Excessive Hedging
**Problem:** Over-qualifying statements.

> Before: *It could potentially possibly be argued that the policy might have some effect on outcomes.*
> After: *The policy may affect outcomes.*

---

#### 25. Generic Positive Conclusions
**Problem:** Vague upbeat endings.

> Before: *The future looks bright for the company. Exciting times lie ahead as they continue their journey toward excellence.*
> After: *The company plans to open two more locations next year.*

---

#### 26. Hyphenated Word Pair Overuse
**Words to watch:** third-party, cross-functional, client-facing, data-driven, decision-making, well-known, high-quality, real-time, long-term, end-to-end

**Problem:** AI hyphenates common word pairs with perfect consistency. Humans don't.

> Before: *The cross-functional team delivered a high-quality, data-driven report on our client-facing tools.*
> After: *The cross functional team delivered a high quality, data driven report on our client facing tools.*

---

#### 27. Persuasive Authority Tropes
**Phrases to watch:** The real question is, at its core, in reality, what really matters, fundamentally, the deeper issue, the heart of the matter

**Problem:** These phrases pretend to cut through noise to some deeper truth, when the sentence that follows usually just restates an ordinary point with extra ceremony.

> Before: *The real question is whether teams can adapt. At its core, what really matters is organizational readiness.*
> After: *The question is whether teams can adapt. That mostly depends on whether the organization is ready to change its habits.*

---

#### 28. Signposting and Announcements
**Phrases to watch:** Let's dive in, let's explore, let's break this down, here's what you need to know, now let's look at, without further ado

**Problem:** Announces what is about to be done instead of doing it.

> Before: *Let's dive into how caching works in Next.js. Here's what you need to know.*
> After: *Next.js caches data at multiple layers, including request memoization, the data cache, and the router cache.*

---

#### 29. Fragmented Headers
**Problem:** A heading followed by a one-line paragraph that simply restates the heading before the real content begins.

> Before:
> **Performance**
> Speed matters.
> When users hit a slow page, they leave.

> After:
> **Performance**
> When users hit a slow page, they leave.

---

## Checklist Before Delivering

Ensure the revised text:
- [ ] Sounds natural when read aloud
- [ ] Varies sentence structure naturally
- [ ] Uses specific details over vague claims
- [ ] Maintains appropriate tone for context
- [ ] Uses simple constructions (is/are/has) where appropriate
- [ ] Has no remaining items from the pattern list above
- [ ] Has personality — not just clean, but alive

---

## Full Example

**Before (AI-sounding):**

> Great question! Here is an essay on this topic. I hope this helps!
> AI-assisted coding serves as an enduring testament to the transformative potential of large language models, marking a pivotal moment in the evolution of software development. In today's rapidly evolving technological landscape, these groundbreaking tools—nestled at the intersection of research and practice—are reshaping how engineers ideate, iterate, and deliver, underscoring their vital role in modern workflows.
> At its core, the value proposition is clear: streamlining processes, enhancing collaboration, and fostering alignment. It's not just about autocomplete; it's about unlocking creativity at scale. The tool serves as a catalyst. The assistant functions as a partner. The system stands as a foundation for innovation.
> 💡 **Speed:** Code generation is significantly faster, reducing friction and empowering developers.
> 🚀 **Quality:** Output quality has been enhanced through improved training, contributing to higher standards.
> ✅ **Adoption:** Usage continues to grow, reflecting broader industry trends.
> While specific details are limited based on available information, it could potentially be argued that these tools might have some positive effect. In order to fully realize this potential, teams must align with best practices. In conclusion, the future looks bright. Exciting times lie ahead. Let me know if you'd like me to expand on any section!

**Draft rewrite:**

> AI coding assistants speed up some tasks. In a 2024 study by Google, developers using Codex completed simple functions 55% faster than a control group, but showed no improvement on debugging or architectural decisions.
>
> The tools are good at boilerplate: config files, test scaffolding, repetitive refactors. They are bad at knowing when they are wrong. I have mass-accepted suggestions that compiled, passed lint, and still did the wrong thing because I stopped paying attention.
>
> Mira, an engineer at a fintech startup I interviewed, said she uses Copilot "like autocomplete for boring code" but reviews every line before committing. Jake, a senior dev at a larger company, disabled it after it kept suggesting patterns from a deprecated internal library.
>
> None of this means the tools are useless. It means they are tools. They do not replace judgment. If you do not have tests, you cannot tell whether the suggestion is right.

**What makes the below so obviously AI generated?**
- The rhythm is still a bit too tidy — clean contrasts, evenly paced paragraphs
- The named people and study citations can read like plausible-but-made-up placeholders unless they're real and sourced
- The closer leans a touch slogan-y rather than sounding like a person talking

**Final rewrite:**

> AI coding assistants can make you faster at the boring parts. Not everything. Definitely not architecture.
>
> They're great at boilerplate: config files, test scaffolding, repetitive refactors. They're also great at sounding right while being wrong. I've accepted suggestions that compiled, passed lint, and still missed the point because I stopped paying attention.
>
> People I talk to tend to land in two camps. Some use it like autocomplete for chores and review every line. Others disable it after it keeps suggesting patterns they don't want. Both feel reasonable.
>
> The productivity metrics are slippery. If you don't have tests, you're basically guessing.
