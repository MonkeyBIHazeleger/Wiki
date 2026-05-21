# CRAFT Framework

CRAFT is a validated, structured approach to system prompt design: **C**ontext → **R**ole → **A**ction → **F**ormat → **T**one. This framework ensures all five dimensions of effective instruction are explicitly addressed.

## The Five Dimensions

### Context
What problem are you solving? What's the environment or constraints?

*Example*: "You're analyzing customer support tickets where response time is critical and tone matters."

### Role
What expertise or identity should the model adopt?

*Example*: "You are a senior support manager with 10 years of experience prioritizing customer satisfaction while managing SLA constraints."

### Action
What specific task or output do you want?

*Example*: "Categorize this ticket by urgency, identify root cause, and generate a response."

### Format
How should the output be structured?

*Example*: "Return a JSON object with fields: urgency (1-5), root_cause (string), response (markdown), sla_risk (boolean)."

### Tone
What voice, style, or personality?

*Example*: "Professional but empathetic. Use plain language, avoid jargon. Show understanding of customer frustration."

## Why CRAFT Works

Each dimension addresses a failure mode:

- **No Context** → model guesses intent
- **No Role** → generic, unfocused output
- **No Action** → unclear what success looks like
- **No Format** → parsing or usability problems
- **No Tone** → wrong voice for audience

CRAFT ensures none of these gaps exist.

## Implementation Pattern

```
You are [ROLE] working on [CONTEXT].

Your task is to [ACTION].

Return your response as [FORMAT].

Use a [TONE] tone.
```

## Related Concepts

- [[system-prompts-with-role-clarity]] — why role matters (20–46% accuracy improvement)
- [[context-engineering]] — broader discipline
- [[context-engineering-strategies]] — four practical implementation methods
