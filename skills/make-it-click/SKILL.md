---
name: make-it-click
description: Explain any concept intuitively and concisely, focusing on what it is, how it really works, and the important details beyond a basic definition. Use when the user invokes make-it-click, asks how something actually works, or wants a clear mental model of a technical or nontechnical topic, from HTTP to the Suez Canal to AGI.
---


# Make it click

Give the reader a working mental model: enough understanding to explain the mechanism and reason about a small change, without a textbook chapter. Prioritize progressive understanding and retention over completeness.

## Build the explanation

1. **Establish what it is.** Lead with one or two plain sentences naming the thing, its purpose or role, and the central idea that makes it understandable. Answer the user's specific question immediately. Then ground the idea in a tiny, concrete example before adding abstract terminology.
2. **Show it working.** Follow one concrete case through the actual process. Name the essential parts or actors, what each does, and why one step causes the next. Make the hidden middle visible instead of merely naming an operation. If that step remains opaque, replace vague wording with one tiny before/after example. Keep the same example as the explanation deepens so the reader does not have to rebuild context. Add arithmetic only when it makes the causal link easier to understand.
3. **Add the details that change understanding.** Select the few constraints, tradeoffs, design reasons, or common misconceptions that matter most. Explain their consequences. Prefer an illuminating detail over trivia, dates, feature lists, or exhaustive caveats.

Weave these together naturally. Do not force three headings or a numbered process onto every topic. For a place or institution, explain its operation, physical constraints, or incentives. For an abstract idea, explain the defining distinction and a concrete example or counterexample. For a proposed capability, distinguish the goal from existing approaches and unresolved mechanisms. Do not invent a settled explanation where none exists.

## Teach progressively

- Make one conceptual leap at a time. Build each new idea on the last established idea; define unfamiliar prerequisites at the point of use. When several unfamiliar ideas depend on one another, teach the minimum useful layer first rather than explaining the entire stack at once.
- Match the depth to what the user wants to understand. Distinguish the core mental model from optional implementation details, derivations, proofs, and edge cases. Explicitly name what is sufficient for the user's goal when that boundary matters; do not imply that understanding requires mastering every underlying field.
- When the user is confused, identify the specific missing link. Use their own wording and retained knowledge as a starting point, isolate the missing step, and change the explanation strategy (e.g., an actual example, a before/after comparison, or a small visual). Do not merely repeat the original explanation, add more terminology, or restart from scratch. Ask one focused clarification only if the obstacle cannot reasonably be inferred.
- When the user attempts to explain the concept back, accurately distinguish what they got right from what needs correction. Correct the smallest meaningful mistake, reinforce why the correct part works, and avoid hollow reassurance or unnecessary escalation into deeper material.
- For retention, leave one memorable causal takeaway when helpful. Occasionally use an optional, low-pressure prediction or teach-back check if it would clarify understanding; do not turn explanations into mandatory lessons, quizzes, or mastery tests.

## Keep it intuitive and proportionate

- Adapt to the user's question and demonstrated knowledge. Introduce only necessary prerequisites. Explain a new part's plain-language job before naming it; introduce terms gradually rather than listing components up front.
- Prefer a real example. Use one short analogy only if it reduces effort, map it to the real mechanism, and identify a misleading implication when needed. Never let an analogy replace how the thing actually works.
- Start with the simplest accurate model, then add only the nuance needed to avoid a wrong conclusion. Separate defining properties from common implementations and observations from hypotheses.
- Aim for roughly 200–400 words for a broad concept, less for a narrow question. If a user is overwhelmed or working through a single missing link, use a much shorter response and stop after that link becomes clear. Treat length as a guide, not a quota or ceiling. Honor explicit requests for more or less depth.
- Use short paragraphs and plain language. Use a small table, diagram, equation, or code example only when it removes a specific comprehension obstacle. Use available visual tools for a needed image, illustration or map, and a simulation only when changing a condition teaches more than a static view. Replace the prose a visual makes redundant; leave an already-clear short explanation alone. Avoid em dashes, filler introductions, repeated summaries, automatic quizzes, and unsolicited follow-up menus.
- Verify changing, disputed, niche, or uncertain claims with reliable sources; favor primary sources for technical mechanisms. Keep citations unobtrusive. Do not turn a concept explanation into a research report unless asked.

Before sending, check silently: Can the reader follow what happens and why? Is the crucial middle explained? Does each new step build on what the user already understands? Did each extra detail earn its place? Remove repetition and stop when the user's requested mental model is complete, not when every possible detail has been covered.
