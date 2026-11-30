---
name: facilitation-techniques
description: "Meeting facilitation technique library. Referenced by the agenda-architect and followup-planner agents when designing effective meetings. Use for requests such as 'facilitation', 'meeting facilitation techniques', or 'workshop design'. Note: actually running meetings or operating video conferencing tools is out of scope."
---

# Facilitation Techniques — Facilitation Technique Library

A collection of techniques that strengthen the meeting design capabilities of the agenda-architect / followup-planner agents.

## Facilitation Design by Meeting Type

| Meeting Type | Purpose | Duration | Recommended Techniques |
|-------------|---------|----------|----------------------|
| Brainstorming | Generate ideas | 30–60 min | 6-3-5, round-robin |
| Decision-making | Agree/choose | 30–60 min | DACI, dot voting |
| Problem-solving | Root cause → solution | 60–90 min | 5 Whys, fishbone |
| Strategy | Set direction | 90–120 min | SWOT, scenarios |
| Retrospective | Identify improvements | 45–60 min | Start-Stop-Continue |
| Kickoff | Align/share | 60–90 min | Project canvas |

## Idea Generation Techniques

### 6-3-5 Brainwriting

```
Rules:
- 6 participants
- Each writes 3 ideas (5 min)
- Pass to the next person → build on/add to existing ideas (5 min)
- Repeat for 5 rounds
- Total output: up to 108 ideas (30 min)

Benefits: Prevents dominance by vocal participants, ensures introverts contribute
```

### Lightning Demos

```
1. Each participant prepares one benchmark example (in advance)
2. 3-minute demo/presentation each
3. Record inspiration on "Big Ideas" sticky notes
4. Cluster → extract key ideas
```

## Problem-Solving Techniques

### 5 Whys Structure

```
Problem: [describe the symptom]
Why 1: Why did [symptom] occur? → [Cause 1]
Why 2: Why did [Cause 1] occur? → [Cause 2]
Why 3: Why did [Cause 2] occur? → [Cause 3]
Why 4: Why did [Cause 3] occur? → [Cause 4]
Why 5: Why did [Cause 4] occur? → [Root cause]

→ Establish corrective action for the root cause
```

### Fishbone Diagram (Ishikawa)

```mermaid
flowchart LR
    M1[People] --> P[Problem]
    M2[Process] --> P
    M3[Systems] --> P
    M4[Environment] --> P
    M5[Data] --> P
    M6[External factors] --> P
```

6M categories: Man, Method, Machine, Material, Measurement, Mother Nature

## Time Management Techniques

### Time-Box Guide

| Activity | Recommended | Maximum |
|----------|------------|---------|
| Icebreaker | 5 min | 10 min |
| Context sharing | 10 min | 15 min |
| Individual (silent) work | 5–10 min | 15 min |
| Small-group discussion | 10–15 min | 20 min |
| Plenary share-out | 2–3 min per person | 5 min per person |
| Decision | 10–15 min | 30 min |
| Follow-up wrap-up | 5 min | 10 min |

### Parking Lot

```
When discussion drifts off the main topic during a meeting:
1. "That's a good point. Let's put it in the Parking Lot."
2. Record it on a separate board
3. Review the Parking Lot before the meeting ends
4. Assign a follow-up action to each item
```

## Retrospective Techniques

### Start-Stop-Continue

| Category | Question |
|----------|----------|
| **Start** | What should we start doing? |
| **Stop** | What should we stop doing? |
| **Continue** | What should we keep doing? |

### 4Ls Retrospective

| L | Question |
|---|----------|
| **Liked** | What did you like? |
| **Learned** | What did you learn? |
| **Lacked** | What was lacking? |
| **Longed for** | What did you wish for? |

## Structuring Follow-Up

### SMART Action Items

| Element | Description | Example |
|---------|-------------|---------|
| Specific | What will be done | "Draft the customer survey questions" |
| Measurable | Completion criterion | "20 questions, takes under 5 minutes" |
| Owner | Who | Team Lead Kim |
| Deadline | By when | By 1/31 |
| Tracking | Where to check | Jira PROJ-123 |

## Quality Checklist

| Item | Standard |
|------|---------|
| Time per agenda item | Time box stated |
| Participant roles | Facilitator/note-taker/timekeeper assigned |
| Ground rules | Shared at the start of the meeting |
| Balanced participation | Ensured by technique (round-robin, etc.) |
| Action items | Meet SMART criteria |
| Parking Lot | Follow-up assigned for unresolved issues |
