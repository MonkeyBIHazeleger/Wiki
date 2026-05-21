# Few-Shot Learning

Few-shot learning is a context engineering technique: providing 2–10 examples of desired behavior in the system prompt or context, allowing models to infer the pattern without explicit instructions.

## Why It Works

Models learn patterns from data. Showing examples is often more effective than describing rules:

**Rule-based** (explicit):
> "Extract person names and capitalize them."

**Few-shot** (implicit):
```
Input: "john smith visited the office"
Output: "John Smith"

Input: "alice and bob met yesterday"
Output: "Alice Bob"
```

Few-shot typically produces more consistent, nuanced behavior.

## Effective Patterns

### 1. Diverse Examples
Show range of inputs and edge cases:
- Simple cases
- Complex cases
- Boundary conditions
- Failure modes to avoid

### 2. Consistent Formatting
Make output structure obvious through examples:
- Show input → output clearly delimited
- Use consistent indentation, quotes, punctuation
- Make the pattern unmistakable

### 3. Strategic Ordering
- Start with simplest examples (anchors understanding)
- Increase complexity gradually
- End with the hardest case or most important pattern

## Token Cost vs. Benefit

Few-shot adds tokens to context but often saves overall cost:

**Without few-shot**: 
- Many failed generations, retry cost = high

**With few-shot**:
- Fewer retries needed, initial quality higher = net savings

A 500-token example section that cuts retries by 50% is a net win.

## When to Use Few-Shot

- **Ambiguous tasks**: Parsing, classification, formatting
- **Stylistic consistency**: Tone, voice, writing style
- **Edge case handling**: Demonstrating error-case behavior
- **New domains**: Novel tasks where models have less training data

## When to Avoid

- **Well-defined tasks**: Math, logic (rules better than examples)
- **Low-context budgets**: When tokens are severely limited
- **Highly complex instructions**: Few examples can't capture all nuance

## Related Concepts

- [[context-engineering]] — example-based engineering
- [[craft-framework]] — Action dimension specifies what examples show
- [[system-prompts-with-role-clarity]] — examples reinforce role behavior
