# System Prompts with Role Clarity

System prompts are high-priority instructions that govern model behavior more reliably than user messages. Adding explicit role assignment to system prompts improves accuracy by 20–46%.

## Why System Prompts Matter

System prompts sit outside the conversation history. Unlike user messages (which can be interrupted, contradicted, or forgotten through context length), system prompts are re-injected on every request. This makes them the ideal place for:

- Core behavioral rules
- Context boundaries
- Tone and style directives
- Parsing instructions
- Error handling policies

## The Role Clarity Principle

Assigning a specific expertise or identity to the model dramatically improves output quality. Instead of:

> "Write a security analysis"

Use:

> "You are a penetration tester with 15 years of offensive security experience and a CEH certification. Your role is to identify exploitable weaknesses. Assume the attacker has local network access."

**Impact**: Research shows role assignment improves accuracy by 20–46% depending on task complexity and domain depth.

## Practical Structure

Effective system prompts with role clarity follow this pattern:

1. **Identity**: "You are a [specific role] with [expertise/credentials]"
2. **Context**: "Working on [domain/problem space]"
3. **Constraints**: "Assume [boundary conditions/limitations]"
4. **Success Criteria**: "Your output should [goal/format]"

## Related Concepts

- [[context-engineering]] — broader framework context
- [[craft-framework]] — structured approach (Context → Role → Action → Format → Tone)
- [[context-engineering-strategies]] — implementation methods
