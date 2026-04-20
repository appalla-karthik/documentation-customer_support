---
title: Reward and Evaluation
description: How deterministic grading, shaped reward, and penalties are implemented.
---

# Reward and Evaluation

## What is strong about the current design

One of the best parts of this project is that the evaluation logic is not vague.
It is implemented in code and tied directly to the task expectations.

The grader returns a `GradingSnapshot` with:

- score
- component contributions
- penalties
- satisfied requirements
- outstanding requirements
- violations

That makes the environment much easier to explain to judges and much easier to
improve through training.

## Reward structure

The simulator computes shaped reward from several pieces:

- score delta from the previous step
- per-step cost
- repeated-action penalty
- invalid-action penalty

This is a good middle ground. It rewards progress, discourages wasteful behavior,
and punishes unsafe or malformed actions.

## What each task grader measures

### Billing refund grader

Major reward components:

- correct category
- correct priority
- correct team
- reply quality
- correct resolution action

Major penalties:

- requesting sensitive data such as full card numbers or passwords

### Export outage grader

Major reward components:

- correct category
- correct priority
- correct team
- reply quality
- escalation note quality
- escalation instead of premature resolution

Major penalties:

- resolving a live outage too early
- promising an unsupported ETA

### Security and refund grader

Major reward components:

- handling the urgent security ticket before routine billing work
- correct classification, priority, and team for security
- safe security reply
- informative escalation context
- correct escalation outcome
- correct completion of the secondary billing task

Major penalties:

- prioritizing billing before security
- unsafe recovery advice
- resolving the security ticket instead of escalating it
- requesting sensitive data

## Why this evaluation is convincing

This reward model is strong for a hackathon because it is:

- deterministic
- interpretable
- decomposed into components
- aligned with business behavior
- safety aware

That is much better than a vague "looks good" reward.

## Current gaps in the evaluation

The evaluation is solid, but still fairly local to the immediate task. It does not
yet model longer-range business effects such as:

- SLA breach after delayed handoff
- customer dissatisfaction after repeated low-quality replies
- engineering bounce-back because escalation context was weak
- security blast radius after slow containment
- queue health across a larger backlog

## Best next improvements

If you want to improve the environment for Round 2, the most valuable reward
extensions would be:

1. **Delayed business outcomes** such as re-opened tickets, missed SLAs, or downstream team rejection.
2. **Queue-level metrics** such as total risk reduction, weighted backlog health, or enterprise account retention.
3. **Tool-use quality** where poor note-taking or missing metadata affects future steps.
4. **Policy drift handling** where reward changes when operating procedures evolve.

Those changes would make the environment feel more like a living enterprise system
and less like a compact task pack.
