---
name: brainstorming
description: Explore requirements, compare approaches and agree on a design before building a feature or changing behavior.
---

# Brainstorming

Start with the intended outcome. Inspect relevant documentation, code and recent
changes before asking the user for information. Separate stated constraints from
your assumptions. For a small, well-defined change, keep the design to a few sentences.

## Understand the problem

If the request spans independent problems, agree on which one to tackle first.
Ask the question most likely to change the design. Use one question at a time,
offer concrete choices where useful, and explain what each choice costs.
Identify a realistic example of success and a failure the solution must handle.

**Exploring approaches:**

- Propose 2-3 different approaches with trade-offs
- Present options conversationally with your recommendation and reasoning
- Lead with your recommended option and explain why

**Presenting the design:**

- Once you believe you understand what you're building, present the design
- Scale each section to its complexity: a few sentences if straightforward, up to 200-300 words if nuanced
- Ask after each section whether it looks right so far
- Cover: architecture, components, data flow, error handling, testing
- Be ready to go back and clarify if something doesn't make sense

**Design for isolation and clarity:**

- Break the system into smaller units that each have one clear purpose, communicate through well-defined interfaces, and can be understood and tested independently
- For each unit, you should be able to answer: what does it do, how do you use it, and what does it depend on?
- Can someone understand what a unit does without reading its internals? Can you change the internals without breaking consumers? If not, the boundaries need work.
- Smaller, well-bounded units are also easier for you to work with - you reason better about code you can hold in context at once, and your edits are more reliable when files are focused. When a file grows large, that's often a signal that it's doing too much.

**Working in existing codebases:**

- Explore the current structure before proposing changes. Follow existing patterns.
- Where existing code has problems that affect the work (e.g., a file that's grown too large, unclear boundaries, tangled responsibilities), include targeted improvements as part of the design - the way a good developer improves code they're working in.
- Don't propose unrelated refactoring. Stay focused on what serves the current goal.

## Agree on a design

Summarize the chosen approach, rejected alternatives, open decisions and
acceptance checks. When a diagram would help, draw it inline. Ask the user
to confirm the design before implementation.

If a written specification is useful, follow the repository's documentation
conventions. Check for contradictions, untestable requirements, missing error
paths and scope creep. If independent review is authorized, share only the
necessary design context. Resolve material issues and get the user's feedback
on revisions. Leave implementation, commits and publication to the agreed scope.
