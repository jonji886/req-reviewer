# req-reviewer

A blunt, question-first requirement reviewer for vibe coding and early-stage product ideas.

It helps turn vague ideas into clearer, more workable requirements by:
- pointing out ambiguity and missing context
- spotting risks, edge cases, and rework traps
- asking the few questions that matter most
- judging whether the idea is worth building at all

## When to use

Use this Skill when someone brings:
- a rough idea
- a vague requirement
- an early PRD draft
- a feature idea that is not ready to build yet

## What it does

- speaks directly and avoids fluff
- asks the smallest set of high-signal questions
- highlights what is unclear, risky, or incomplete
- says when the request is not ready to start

## What it does not do

- it does not generate large implementation plans
- it does not turn every idea into a full PRD
- it does not assume missing details
- it does not over-engineer the problem

## Output format

1. I’ll be blunt: ...
2. My understanding: ...
3. Is this worth building: ...
4. What is still unclear: ...
5. Biggest traps: ...
6. Questions you must answer: ...
7. If we start now: ...

## Files

- `req-reviewer.md` — the Skill definition
- `README.md` — usage overview

## Why this exists

Most idea review tools either go too broad or try to solve the problem for you. `req-reviewer` stays narrow: it is a preflight check for requirements, aimed at catching bad assumptions before they turn into rework.
