---
name: document-rewrite
description: Reorder an existing document from the outside in (big picture first, details last), then review each section for a useful diagram. Use when the author asks to rewrite, restructure or reorder a document, says its flow is wrong, wants it "top-down" or "from outside toward inside", or asks to add diagrams section by section. Do not use it for one new section, a new document or an epic file.
---

# Document rewrite

This skill adds the ordering and the checks of a rewrite. The `writing` output style still governs the prose and the diagrams.

## Phase 1: Rewrite

1. **Inventory:** List every claim, probe result, marker and cross-reference first, because the rewrite moves facts and never drops them, except an experiment date that adds nothing. Keep a date that shows how old a result is, such as a probe of one library version.
2. **Correct the premise:** When the request states something wrong, say so before writing.
3. **Order by layer:** Order the sections by these layers, putting a section that fits two layers at the outer one:
   - **Big picture:** It covers the parts, how they depend on each other and where the project's code touches them.
   - **Black box:** It covers what goes in and what comes out.
   - **Structure:** It covers the parts inside and how they connect.
   - **State over time:** It covers what persists across calls.
   - **Each part:** It covers one part per section, from coarse to fine.
   - **Lowest mechanism:** It covers the detail that no other section needs.
4. **Separate general and project content:** When a section mixes general knowledge with project details, state the general knowledge first and put the project's example in a subsection. Start that heading with `[Example]` after its number, such as `3.4.1 [Example] Middleware in this project`, so a reader can tell general knowledge from this project's use of it.
5. **Merge and renumber:** Merge duplicate facts, then renumber the headings, the contents list and every internal reference.
6. **Report and stop:** Report the new order, the merges, the removed dates and the new claims, then ask before committing.

## Phase 2: Diagram pass

The pass can also run on its own:

1. **Decide per section:** Add a diagram for a flow, a loop, a dependency, a decision, a contrast, or a class hierarchy and its relations. Skip a section when a table, list or existing diagram already shows the idea, because a second view of the same idea adds length without clarity.
2. **Draw from the source:** When the real structure can be printed, such as a graph from `get_graph()`, draw from that output.
3. **Check the syntax:** Declare a subgraph before an outside edge refers to its nodes, and quote labels that contain brackets or braces. Render the blocks, or report that they were checked only by reading.
4. **Report:** List the sections that got a diagram, and group the skipped ones by reason.
