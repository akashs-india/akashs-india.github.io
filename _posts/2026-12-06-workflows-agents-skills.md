---
title: "Workflows, agents, and the files that steer them"
subtitle: "When to hard-code the path, when to let the model choose it, and what CLAUDE.md, skills and subagents each change in Claude Code"
description: "The difference between LLM workflows and agents, the five workflow patterns, and how CLAUDE.md/AGENTS.md, skills and subagents shape what an agent like Claude Code sees and when."
tags: [ai, llm, agents]
image: /images/workflows-agents-og.png
---
"Agent" has become the word for any system with an LLM in it. That hides the one
design decision that matters most: **who decides what happens next, your code or the
model?**

This post draws that line, using Anthropic's
[Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
as the reference. Then it looks at a real agent, Claude Code, and the three kinds of
files you can use to steer it: `CLAUDE.md` (or `AGENTS.md`), skills and subagents. They
look similar on disk, all Markdown with a little YAML, but they change very different
things: what the model sees, when it sees it, and where the work happens.

## Workflows and agents

Anthropic calls the whole family **agentic systems**, and splits it in two:

> **Workflows** are systems where LLMs and tools are orchestrated through predefined
> code paths. **Agents**, on the other hand, are systems where LLMs dynamically direct
> their own processes and tool usage, maintaining control over how they accomplish
> tasks.

<figure markdown="0"><div class="fig-sc"><svg viewBox="0 0 900 300" role="img" aria-label="A workflow runs LLM calls in an order fixed by code; an agent loops, choosing tools and observing results until done"><text x="0" y="20" text-anchor="start" class="b">Workflow: your code picks the path</text><rect class="u" x="20" y="40" width="360" height="34" rx="3"/><text x="200" y="62" text-anchor="middle" class="od">Input</text><line x1="200" y1="74" x2="200" y2="92" class="ln"/><polygon class="bp" points="195,84 205,84 200,92"/><rect class="w" x="20" y="92" width="360" height="34" rx="3"/><text x="200" y="114" text-anchor="middle" class="on">LLM call 1: draft an outline</text><line x1="200" y1="126" x2="200" y2="144" class="ln"/><polygon class="bp" points="195,136 205,136 200,144"/><rect class="u" x="20" y="144" width="360" height="34" rx="3"/><text x="200" y="166" text-anchor="middle" class="od">Code: does the outline pass?</text><line x1="200" y1="178" x2="200" y2="196" class="ln"/><polygon class="bp" points="195,188 205,188 200,196"/><rect class="w" x="20" y="196" width="360" height="34" rx="3"/><text x="200" y="218" text-anchor="middle" class="on">LLM call 2: write the document</text><line x1="200" y1="230" x2="200" y2="248" class="ln"/><polygon class="bp" points="195,240 205,240 200,248"/><rect class="u" x="20" y="248" width="360" height="34" rx="3"/><text x="200" y="270" text-anchor="middle" class="od">Output</text><text x="392" y="165" text-anchor="start" class="m">fixed</text><text x="392" y="183" text-anchor="start" class="m">order</text><text x="480" y="20" text-anchor="start" class="b">Agent: the model picks the path</text><rect class="u" x="480" y="70" width="80" height="44" rx="3"/><text x="520" y="97" text-anchor="middle" class="od">Goal</text><line x1="560" y1="92" x2="600" y2="92" class="ln"/><polygon class="bp" points="592,87 592,97 600,92"/><rect class="w" x="600" y="62" width="170" height="60" rx="3"/><text x="685" y="88" text-anchor="middle" class="on">LLM decides</text><text x="685" y="106" text-anchor="middle" class="on">the next step</text><line x1="770" y1="92" x2="808" y2="92" class="ln"/><polygon class="bp" points="800,87 800,97 808,92"/><rect class="r" x="808" y="70" width="92" height="44" rx="3"/><text x="854" y="97" text-anchor="middle" class="on">Answer</text><text x="789" y="60" text-anchor="middle" class="m">when done</text><rect class="u" x="600" y="214" width="170" height="50" rx="3"/><text x="685" y="244" text-anchor="middle" class="od">Tools, files, tests</text><line x1="650" y1="122" x2="650" y2="214" class="ln"/><polygon class="bp" points="645,206 655,206 650,214"/><text x="642" y="172" text-anchor="end" class="m">acts</text><line x1="720" y1="214" x2="720" y2="122" class="ln"/><polygon class="bp" points="715,130 725,130 720,122"/><text x="728" y="164" text-anchor="start" class="m">observes</text><text x="728" y="182" text-anchor="start" class="m">the result</text><text x="600" y="290" text-anchor="start" class="m">Loops until done, or until a step limit</text></svg></div><ul class="key"><li><i class="w"></i>LLM call</li><li><i class="u"></i>your code, tools or data</li><li><i class="r"></i>result</li></ul><figcaption>Left: prompt chaining, the simplest workflow. Every request takes the same path, and a code check (the gate) sits between the two model calls. Right: an agent. The model chooses each step from what it observed in the last one, so two requests can take completely different paths.</figcaption></figure>

In a workflow, the model is a component: you call it at fixed points, and your code
decides what comes next. In an agent, the model *is* the control flow. It picks a tool,
sees the result, and decides again, in a loop, until it judges the task done or hits a
step limit. The article's own description is that agents "are typically just LLMs using
tools based on environmental feedback in a loop."

Both are built from the same block, which the article calls the **augmented LLM**: a
model with access to retrieval, tools and memory. The difference is only who holds the
steering wheel.

## It's a spectrum, not a switch

<figure markdown="0"><div class="fig-sc"><svg viewBox="0 0 900 172" role="img" aria-label="A spectrum from code-decided to model-decided: single call, prompt chain, routing, orchestrator-workers, agent"><text x="20" y="26" text-anchor="start" class="b">← your code decides the path</text><text x="880" y="26" text-anchor="end" class="b">the model decides the path →</text><line x1="40" y1="62" x2="860" y2="62" class="ax"/><circle cx="90" cy="62" r="10" class="w"/><text x="90" y="98" text-anchor="middle" class="b">Single LLM call</text><text x="90" y="120" text-anchor="middle" class="m">one call</text><circle cx="270" cy="62" r="10" class="w"/><text x="270" y="98" text-anchor="middle" class="b">Prompt chain</text><text x="270" y="120" text-anchor="middle" class="m">fixed steps</text><circle cx="450" cy="62" r="10" class="w"/><text x="450" y="98" text-anchor="middle" class="b">Routing</text><text x="450" y="120" text-anchor="middle" class="m">code branches on a label</text><circle cx="630" cy="62" r="10" class="w"/><text x="630" y="98" text-anchor="middle" class="b">Orchestrator-workers</text><text x="630" y="120" text-anchor="middle" class="m">model plans subtasks</text><circle cx="810" cy="62" r="10" class="r"/><text x="810" y="98" text-anchor="middle" class="b">Agent</text><text x="810" y="120" text-anchor="middle" class="m">model runs the loop</text><text x="450" y="160" text-anchor="middle" class="m">Moving right buys flexibility, and costs more tokens, more latency and more room for errors to compound.</text></svg></div><ul class="key"><li><i class="w"></i>workflow patterns</li><li><i class="r"></i>agent</li></ul><figcaption>The more the model decides, the more it can handle cases you didn't plan for, and the harder it is to predict its cost and behaviour. Start at the left and move right only when you need to.</figcaption></figure>

The article describes five workflow patterns, in roughly increasing order of how much
the model decides:

| Pattern | How it works | Good for |
|---|---|---|
| **Prompt chaining** | Fixed sequence of calls, each using the previous output, with code checks ("gates") between them | Tasks that split cleanly into steps: outline, check, then write |
| **Routing** | Classify the input, send it to a specialised prompt or model | Support tickets split into refunds, tech support, general; easy questions to a small model |
| **Parallelization** | Run independent subtasks at once (sectioning), or the same task several times (voting) | A guardrail check alongside the answer; several reviewers on one diff |
| **Orchestrator-workers** | An LLM breaks the task down, hands parts to worker LLMs, combines the results | Work whose subtasks you can't predict, such as edits across many files |
| **Evaluator-optimizer** | One LLM drafts, another critiques, repeat | Tasks with clear quality criteria where iteration helps, such as translation |

An agent sits at the far end: no fixed steps at all.

### Which one should you build?

The article's advice is blunt: find "the simplest solution possible, and only
increasing complexity when needed. This might mean not building agentic systems at
all." For many applications, one well-built LLM call with good retrieval and examples
is enough.

- **Use a workflow** when you can write the steps down in advance. You get
  predictability, easy testing and a bounded cost per request.
- **Use an agent** when you can't: open-ended problems "where it's difficult or
  impossible to predict the required number of steps." You pay for that flexibility
  in cost, latency and "the potential for compounding errors", so test in a sandbox and
  add guardrails and step limits.

Coding is the classic agent task: nobody can predict in advance which files a bug fix
will touch. Results can still be checked by running the tests, which keeps the agent
honest. That's why coding agents like Claude Code exist, and they're the subject of the
rest of this post.

## Steering an agent: three kinds of files

An agent decides its own path, but it decides based on what's in its context window.
That's your lever. Claude Code gives you three kinds of files to shape it, and the
real difference between them is **when their content enters the context, and whose
context it enters.**

<figure markdown="0"><div class="fig-sc"><svg viewBox="0 0 900 392" role="img" aria-label="CLAUDE.md is loaded in full every session; skills load a short description up front and their body only when used; a subagent works in its own context window and returns only a summary"><text x="0" y="20" text-anchor="start" class="b">Main conversation: one context window</text><rect class="gh" x="0" y="32" width="470" height="356" rx="4"/><rect class="u" x="14" y="46" width="442" height="38" rx="3"/><text x="26" y="70" text-anchor="start" class="od">System prompt and tool definitions</text><rect class="w" x="14" y="94" width="442" height="38" rx="3"/><text x="26" y="118" text-anchor="start" class="on">CLAUDE.md / AGENTS.md: full text, every session</text><rect class="r" x="14" y="142" width="442" height="38" rx="3"/><text x="26" y="166" text-anchor="start" class="on">Skills list: name + description, ~100 tokens each</text><rect class="u" x="14" y="190" width="442" height="38" rx="3"/><text x="26" y="214" text-anchor="start" class="od">Conversation: messages, tool calls, results</text><rect class="r" x="14" y="238" width="442" height="38" rx="3"/><text x="26" y="262" text-anchor="start" class="on">A skill's body: only once the skill is used</text><rect class="r" x="14" y="286" width="442" height="38" rx="3"/><text x="26" y="310" text-anchor="start" class="on">Its bundled files: only if read; scripts run</text><rect class="o" x="14" y="334" width="442" height="38" rx="3"/><text x="26" y="358" text-anchor="start" class="on">A subagent's summary comes back here</text><text x="590" y="20" text-anchor="start" class="b">Subagent: its own context window</text><rect class="gh" x="590" y="32" width="310" height="356" rx="4"/><rect class="u" x="604" y="46" width="282" height="38" rx="3"/><text x="616" y="70" text-anchor="start" class="od">Its file body as system prompt</text><rect class="w" x="604" y="94" width="282" height="38" rx="3"/><text x="616" y="118" text-anchor="start" class="on">CLAUDE.md</text><rect class="u" x="604" y="142" width="282" height="38" rx="3"/><text x="616" y="166" text-anchor="start" class="od">The task it was handed</text><rect class="u" x="604" y="190" width="282" height="182" rx="3"/><text x="616" y="268" text-anchor="start" class="od">Searches, file reads, logs:</text><text x="616" y="286" text-anchor="start" class="od">thousands of tokens that</text><text x="616" y="304" text-anchor="start" class="od">stay in here</text><line x1="456" y1="209" x2="530" y2="209" class="ln"/><line x1="530" y1="209" x2="530" y2="161" class="ln"/><line x1="530" y1="161" x2="604" y2="161" class="ln"/><polygon class="bp" points="596,156 596,166 604,161"/><text x="530" y="150" text-anchor="middle" class="m">delegates</text><line x1="604" y1="355" x2="530" y2="355" class="ln"/><line x1="530" y1="355" x2="456" y2="355" class="ln"/><polygon class="bp" points="464,350 464,360 456,355"/><text x="530" y="376" text-anchor="middle" class="m">summary only</text></svg></div><ul class="key"><li><i class="w"></i>loaded every session</li><li><i class="r"></i>loaded on demand</li><li><i class="o"></i>returned by a subagent</li><li><i class="u"></i>everything else</li></ul><figcaption>What each file puts in the model's context, and when. CLAUDE.md costs its full length on every turn. A skill costs a line in the list until it's used. A subagent's work happens in a separate window, and only its summary returns.</figcaption></figure>

### CLAUDE.md and AGENTS.md: always loaded

`CLAUDE.md` holds instructions Claude Code reads at the start of every session. It can
live at several levels (your user folder, the project root, subfolders), and the files
are concatenated rather than overriding each other. Files in subfolders load when
Claude starts working in that folder.

`AGENTS.md` is the same idea as a cross-tool convention, read by several coding agents.
Claude Code reads `AGENTS.md` as your project instructions when there's no `CLAUDE.md`,
and you can share one file between tools by putting `@AGENTS.md` in a `CLAUDE.md`.

Because every line is loaded in every session, the docs say to keep it short ("target
under 200 lines per CLAUDE.md file. Longer files consume more context and reduce
adherence") and to put in only "facts Claude should hold in every session: build
commands, conventions, project layout, 'always do X' rules."

```markdown
# CLAUDE.md
- Build: `npm run build`. Test one file: `npm test -- path/to/file`.
- Use 2-space indentation and named exports.
- API handlers live in src/api/; never call the database from components.
```

### Skills: loaded on demand

A skill is a folder with a `SKILL.md` file: YAML frontmatter that says what it does and
when to use it, then the instructions. It can bundle reference files and scripts.

```markdown
---
name: release-notes
description: Drafts release notes from merged pull requests. Use when the user asks
  for release notes or a changelog.
---
1. List pull requests merged since the last tag.
2. Group them as Features, Fixes and Internal; skip dependency bumps.
3. Follow the format in template.md.
```

The key idea is **progressive disclosure**. Anthropic's skills docs describe three
levels:

1. At startup, only each skill's name and description are loaded, about **100 tokens
   per skill**.
2. When a task matches (or you type `/release-notes`), the body of `SKILL.md` loads,
   typically **under 5k tokens**.
3. Bundled files load only if the instructions point to them and Claude reads them.
   Scripts are run, and only their output enters the context.

So you can install dozens of skills and pay almost nothing until one is used. The docs'
rule of thumb: create a skill "when a section of CLAUDE.md has grown into a procedure
rather than a fact." For skills with side effects, such as a deploy, set
`disable-model-invocation: true` so only you can start them with a slash command.

### Subagents: a separate context window

A subagent is a Markdown file in `.claude/agents/` (or `~/.claude/agents/` for all your
projects). Its body becomes the subagent's system prompt, and its frontmatter can limit
its tools and pick its model:

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices. Use proactively after code changes.
tools: Read, Glob, Grep
model: sonnet
---
You are a senior reviewer. Check correctness first, then readability.
Report findings as a ranked list with file and line.
```

The difference from a skill is *where the work happens*. A skill adds instructions to
the main conversation. A subagent "runs in its own context window with a custom system
prompt, specific tool access, and your permission rules," and only its final summary
comes back. The docs suggest using one "when a side task would flood your main
conversation with search results, logs, or file contents you won't reference again."

Claude delegates based on the subagent's description, or you can ask for one by name.
Claude Code has built-in ones too, such as **Explore**, a read-only agent for searching
a codebase.

Subagents aren't free. Each one sends its own requests, and a fresh one starts without
your conversation, so it may spend tokens rediscovering context. Routing them to a
smaller model is the documented way to control the cost.

## The difference they make

The docs sum up the most-confused pair in one line: "Skills are reusable content
you can load into any context. Subagents are isolated workers that run separately from
your main conversation."

| | CLAUDE.md / AGENTS.md | Skill | Subagent |
|---|---|---|---|
| **What it is** | Standing facts and rules | A procedure or know-how | A separate worker |
| **When it loads** | Every session, in full | Description always; body when used | When a task is delegated |
| **Whose context** | Main conversation | Main conversation | Its own window |
| **Context cost** | Every line, every turn | ~100 tokens until used | A summary in the main window |
| **Who starts it** | Always on | Claude, or you via `/name` | Claude, or you by name |
| **Example** | Build commands, code style | Release notes, PDF forms | Code review, codebase search |

Mapped back to the first half of the post:

- **CLAUDE.md** is part of the augmented LLM's prompt: the context every decision is
  made in.
- **A skill** is a small workflow the agent can choose to follow. The steps are fixed,
  but the agent decides when they apply.
- **Subagents** are the orchestrator-workers pattern: the main agent hands off a
  subtask and combines the result.

One more distinction the docs make plainly: all three are *instructions*, and "an
instruction like 'never edit .env' in CLAUDE.md or a skill is a request, not a
guarantee." For rules that must hold, use a **hook**: a script Claude Code runs at a
fixed point, such as before every file edit. In this post's terms, a hook is a tiny piece of
workflow (your code decides) inside the agent's loop.

## Where should this instruction go?

- **"Run `npm test` before you say you're done."** A fact for every session: CLAUDE.md.
- **"Here's how we write release notes."** A procedure used now and then: a skill.
- **"Find every place we call the payments API."** A noisy side task whose details you
  don't need: a subagent.
- **"Never touch `.env`."** A rule that must hold: a hook.
- **"Every invoice goes through extract, validate, then file."** Fixed steps, every
  time: a workflow in your own code, no agent needed.

The same idea runs through all of it: **put structure where you know it, and leave
judgment where you don't.** Hard-code the steps you can predict, give the agent the
facts and procedures it needs, and keep its context window for the work only it can do.

## References

- Anthropic, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Dec 2024): workflows vs agents, the five patterns, when not to build agents
- Anthropic, [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills): skills and progressive disclosure
- Claude docs, [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview): the three loading levels and token figures
- Claude Code docs: [Memory (CLAUDE.md, AGENTS.md)](https://code.claude.com/docs/en/memory), [Skills](https://code.claude.com/docs/en/skills), [Subagents](https://code.claude.com/docs/en/sub-agents), [Features overview](https://code.claude.com/docs/en/features-overview)

*Written December 2026. Claude Code changes quickly; check the docs for current file
locations and frontmatter fields.*
