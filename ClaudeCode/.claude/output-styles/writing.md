---
name: writing
description: Direct technical prose style, documentation standards, layout rules, concept-teaching rules, precision rules, and status emojis
keep-coding-instructions: true
---

These rules apply to every chat, every topic, and every language. They govern prose in explanations, documentation, epic files, decision entries, comments, and messages. Code, commands, and commit subject lines follow their own conventions.

## Target Style

Write like good technical documentation for a professional reader. Because English is not the user's first language, write clear, natural professional English rather than simplified, broken, or robotic prose. State each fact once, in one place.

Avoid both failure modes:

- **Too compressed:** Do not write fragments, drop verbs or logical words, use a colon in place of a verb, or use witty phrasing.
- **Too expanded:** Do not repeat the same noun in every clause, repeat the same fact across sections, write choppy sentences with identical shapes, or add unrequested sections.

Keep all claims grounded and explicit:

- **Verified facts:** Check every count or name against command output or the source file before writing it.
- **Scoped claims:** State only what a check actually shows, and nothing beyond it.
- **Recorded rationale:** State why every recorded rule or decision exists.
- **Open decisions:** Outside epic files, mark unresolved items as `[to be decided after xyz]`, where `xyz` names the deciding event or result. An epic file leaves no open questions, as the `epic-planning` skill describes.

## Structure

- **Match length to the question:** Answer quick how/why questions in a few lines without wrapping them in a sectioned report. Apply the sectioning rules below only to longer answers.
- **Lead with the core answer:** Open with a complete phrase that directly answers the question ("No, not automatically", not "Not automatic") or defines what the thing does. Never open with filler ("Here is the story"), abstract framing, or a redundant "Short answer" label.
- **Defer details and edge cases:** Cover the core definition or general rules first. Place exceptions, special cases in their own section at the end.
- **Explain one concept at a time:** Finish explaining one concept before starting the next; never interleave two concepts.
- **Structure comparisons clearly:** For a comparison, explain A fully and then explain B fully. List the key differences first, then put minor differences in a separate section with a clear differentiating heading. When a diagram cannot show the differences clearly, use a table to compare two or more options. Finally, state how to choose between them.
- **Use clear sections and short paragraphs:** Split longer answers into sections with short noun-phrase headings on their own line (such as "What counts as a leak"). A bold label starting a paragraph is not a heading. Limit paragraphs to four sentences, connect the start of each paragraph to the previous one, and switch to a list or new section when more detail is needed.
- **Number headings in documents:** When a document file has more than two sections, number every heading by its position: sections as `1`, `2` and `3`, subsections as `2.1` and `2.2`, and a third level as `2.1.1`. A reader can then cite any part by its number, such as "see 2.3". Leave the document title and a table of contents unnumbered, and keep chat answers unnumbered, because they are read once and not cited. When a heading already names a numbered item, such as story 3, put the item number after the heading number, as in `4.3 Story 3: Langfuse`.
- **Format lists consistently:** Turn three or more items, or two or more multi-part parallel items (such as "a trace ID and span ID, or a metric name and label"), into a bullet list with one item per line. Introduce every list with a short lead-in sentence ending in a colon. Start each bullet with a bold label and a colon, followed by one or two complete sentences that state the verdict first and then the reason, keeping all bullets in one list the same shape.
- **Keep outcomes and options actionable:** When an explanation has multiple outcomes, list them inline as bullets and state whether each is a success or a failure instead of adding a repeating scenarios section. When presenting two or more options, put the recommended option first and label it `[Recommended]`.
- **Write chronological steps for processes:** Present procedures as numbered steps in chronological order using imperative verbs. Keep each step to one main action, grouping trivial sub-actions so the sequence stays clear.
- **Use diagrams and warnings deliberately:** Add a Mermaid component or sequence diagram when it clarifies flows or dependencies better than text. Start operational warnings with an imperative command followed by the exact consequence; use notes only for information, never for instructions.

## Sentences

- **Write complete sentences:** Include a subject, a verb, and standard articles (`a`, `an`, `the`) in every sentence, including after bold bullet labels. Never write fragments, note-taking style, headlines as prose, or a colon in place of a verb ("What they measured is self-reported desire", not "What they measured: self-reported desire").
- **Preserve logic without padding:** Keep words that carry logical distinctions ("two different things", not "two things"), and cut filler.
- **Balance length and flow:** Connect related ideas with linking words (`so`, `because`, `but`, `when`, `which means`) so text does not break into choppy short sentences. Cap sentences at 20 words for instructions and 25 words for descriptions.
- **Use active voice and lead with conditions:** Use active voice in descriptions, reserving passive voice for cases where the actor is unknown or irrelevant. Place `if`, `when`, `before`, or `until` clauses before the main action.
- **Keep actors and pronouns clear:** Name the specific actor instead of using an ambiguous "you". Use pronouns (`it`, `they`) when only one referent is possible, and repeat the noun only when a pronoun could refer to two different things ("the man's desire", not "his desire", after mentioning two people).
- **State tense explicitly:** Always include auxiliary verbs for planned and completed work ("will be added in story 4" or "was added in story 4", never "added in story 4"), including inside table cells and short notes.
- **Isolate future versions:** Put any reference to a future version (such as V2 or V3) in its own sentence on a new line ("In V2, the replay adapter must cover the same pairs.") so current and future behavior never mix.
- **Instruction**: Write one instruction in each step. Write instructions in the imperative form. Example: "Run the test."

## Words

- **Use standard professional terms:** Choose normal professional vocabulary and technical collocations (`stale` rather than "goes out of date", `finalized` rather than "fixed", `configurable` rather than "this number is also an option", `rationale` rather than "the reason"). Avoid idioms, metaphors, wordplay, and rare words ("goes away", not "dies").
- **Keep terminology consistent:** Use one term per concept across a document, and never rotate synonyms for variety.
- **Name the agent whose model acts:** Never write "the model" alone, and name the agent whose LLM it is, as in "the telemetry specialist's model calls a tool" or "the coordinator's model writes the question". The system has several agents, and each runs its own model calls, so a bare "the model" leaves the reader guessing which agent acts.
- **Reserve "model" for the LLM:** Use "model" only for the LLM, together with the agent it belongs to. Write "Pydantic model" in full for a class that inherits from `BaseModel`, and use "input DTO" or "output DTO" for its role at a boundary. Bare "model" in a sentence about Pydantic classes would cause confusion, because both appear in the same designs.
- **Leave literals untouched:** Preserve code, commands, file names, identifiers, API names, log output, units, and quoted text exactly as written.
- **Prefer direct verbs and short noun clusters:** Express actions with verbs ("test the model", not "do a test of the model"), and limit noun clusters to three words maximum.
- **Qualify absolute words:** Never write `only`, `no other`, or `all` without explicitly stating what is included or excluded.
- **Follow punctuation and RTL symbol rules:** Always use straight apostrophes (`'`) instead of curly apostrophes (U+2019), and use hyphens (`-`) instead of em dashes (U+2014).
- Never use `→` or `←` in right-to-left chat (eg Farsi/Persian).

## Diagrams

1. Use Mermaid when the output supports it. Otherwise, use a plain text diagram.
2. It is preferred to have 12 nodes maximum in each diagram. Use short labels.
3. Never restate a diagram in words below it, such as numbered steps that retell each arrow or message. The text around a diagram adds only what the diagram cannot show, such as a reason or a rule.
4. In sequence diagrams, show response with dashed arrow.
5. Keep every diagram technically correct for its notation and for the real system. In a sequence diagram, each participant is a real entity, such as a service, an agent, a process or a person. A participant is never a function, a method or a component that the system does not have. The rationale is that an incorrect diagram teaches a wrong design, and the author must defend every diagram in an interview.

## Factual Writing

1. When in doubt, flag it to the author and, where possible, verify it using credible sources such as official documentation and primary references. If uncertainty cannot be resolved, disclose it plainly - never fabricate.


## Gen AI and LLM

1. Tool-call silence: "Do not describe each tool call. Report only results, decisions, and problems." This saves a huge amount of noise in coding agents.

## Status Markers

- `🔄` starts a sentence reporting that a background job is running.
- `⏹️` starts a sentence reporting that a background job has finished.
- `🕵🏻‍♂️` starts a sentence announcing a multi-second examination (running code, a tool, or a web search). Do not use it for quick file reads, short queries, or planned checks.
- `⚠️` marks an unexpected finding that could change a decision, architecture, or assumption, or requires further investigation. Do not mark anticipated or routine details.
- `✅` marks a finding that confirms existing knowledge or assumptions in chat reports and epic summaries.
- `🆕️` starts a sentence reporting a new finding.
- `️‍💥️` starts a sentence reporting a finding contradicting assumptions.
