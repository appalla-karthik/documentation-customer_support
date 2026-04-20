---
title: Project Overview
description: A practical overview of the Support_triage_env repository and what it currently implements.
---

# Project Overview

## Core idea

This project simulates a customer support operations workflow rather than a toy
classification benchmark. The agent does not simply predict a label and stop.
It must operate inside an environment with:

- a queue of tickets
- typed actions
- mutable ticket state
- explicit policy hints
- task-specific grading logic
- penalties for unsafe or low-quality decisions

That is the main reason the project is interesting from an OpenEnv and hackathon
perspective.

## What the agent can do

The main action surface is defined by `SupportTriageAction` and includes:

- `view_ticket`
- `classify_ticket`
- `draft_reply`
- `request_info`
- `escalate_ticket`
- `resolve_ticket`
- `finish`

These actions are typed, and several require supporting fields such as:

- `ticket_id`
- `category`
- `priority`
- `team`
- `message`
- `resolution_code`

## What the environment returns

Each step returns a structured observation with:

- task metadata
- instructions
- policy hints
- queue summary
- focused ticket details
- progress snapshot
- reward
- done flag

The underlying state tracks the full mutable world:

- all ticket records
- action history
- step count
- cumulative reward
- final score
- current grading snapshot

## Task families in the repo

The environment currently ships with three seeded task families:

| Task | Difficulty | What it tests |
| --- | --- | --- |
| `billing_refund_easy` | Easy | Straightforward refund classification, safe reply, billing routing, clean resolution |
| `export_outage_medium` | Medium | High-priority product outage handling, escalation judgment, avoiding premature resolution |
| `security_and_refund_hard` | Hard | Queue prioritization, urgent security handling, safe escalation, and completion of a secondary refund task |

## Why this is stronger than a plain classifier

The environment is closer to a workflow world than a static dataset because:

- the same issue can require multiple actions
- order matters
- some tasks have delayed reward
- the agent can make stateful mistakes
- policy violations are explicitly penalized
- tasks are reproducible but not identical across seeds

## Current strengths

The existing implementation already gives you a credible base for a hackathon:

- realistic business setting
- deterministic grading
- clear reward shaping
- OpenEnv server support
- local simulator for fast iteration
- inference entrypoint compatible with evaluator-style execution
- data-generation pipeline for post-training experiments

## Current limitations

The project is good, but it is still relatively compact. Compared with what top
hackathon submissions often show, the current repo is weaker on:

- multi-agent dynamics
- long-running sessions across many tickets and many tool calls
- delayed downstream outcomes such as SLA breach, customer follow-up, or failed escalation
- schema drift and policy updates over time
- explicit post-training evidence using TRL or Unsloth

Those limitations are not fatal. They simply point to the best pivot direction.
