# Default document template

Use this skeleton. **Skip sections** that genuinely do not apply — do not pad with empty headings.

```markdown
# <Clear title>

Read this first:

- **Purpose:** <why this exists>
- **Main rule:** <most important safety or ownership rule>
- **User outcome:** <what changes for the user>
- **Current risk:** <important known risk, or "No major risk identified">

## 1. One-Screen Overview

<One sentence introducing the diagram.>

```mermaid
flowchart LR
    A[Entry point] --> B[Main system]
    B --> C[Outcome]
```

What this means:

- <takeaway>
- <takeaway>
- <takeaway>

## 2. Manager Summary

| Question | Short answer |
|----------|--------------|
| What is this? | <answer> |
| Why is it needed? | <answer> |
| What does code control? | <answer> |
| What does the user or client control? | <answer> |
| What is persisted? | <answer> |
| What is the main risk? | <answer> |

## 3. Main Rule

<Responsibility diagram or mental model.>

> **Main rule:** <one memorable sentence>

## 4. Why This Exists

| Problem | Impact |
|---------|--------|
| <problem> | <impact> |

## 5. Before

<Current behaviour diagram — skip if not a change doc.>

Key problems:

- <problem>

## 6. After

<New or proposed behaviour diagram.>

Key improvements:

- <improvement>

## 7. Before vs. After

| Area | Before | After | Why it matters |
|------|--------|-------|----------------|
| <area> | <old> | <new> | <impact> |

## 8. Main Request or User Flow

```mermaid
sequenceDiagram
    participant User
    participant Entry
    participant Controller
    participant Backend
    User->>Entry: Request
    Entry->>Controller: Process
    Controller->>Backend: Read or write
    Backend-->>User: Result
```

## 9. Important Alternate Flow

<State diagram, fallback, focused flow, or error branch when relevant.>

## 10. Easy Example

### Input

```text
<example input>
```

### What happens

```mermaid
flowchart LR
    Input --> Step1 --> Step2 --> Result
```

### Result

```text
<example result>
```

## 11. Important Components

| Component | Responsibility | Does not own |
|-----------|----------------|--------------|
| `<component>` | <job> | <boundary> |

## 12. State Ownership

| State | Owner | Persistence | Important note |
|-------|-------|-------------|----------------|
| <state> | <owner> | <durability> | <note> |

## 13. Validation and Safety

Safety rules:

- <rule>

## 14. Error Handling

| Failure | User-visible behaviour | Recovery |
|---------|------------------------|----------|
| <failure> | <behaviour> | <recovery> |

## 15. What We Are Changing

- <confirmed change only>

## 16. What We Are Not Changing

- <unchanged boundary>

## 17. Non-Goals

- <out-of-scope item>

## 18. File Map

| File | Job |
|------|-----|
| `<path>` | <job> |

## 19. Current Risks

| Risk | Impact | Status or mitigation |
|------|--------|----------------------|
| <risk> | <impact> | <status> |

## 20. Success Checklist

- [ ] <observable condition>
- [ ] <observable condition>

## 21. Quick Verification

```bash
<safe verification command>
```

Expected:

```text
<expected result>
```

## 22. Open Questions or Assumptions

- <question or assumption>

## 23. Conclusion

<One or two short paragraphs restating main idea, value, and boundary.>
```

## Primary questions the doc must answer

1. What is this?
2. Why does it exist?
3. What is the single most important rule?
4. Who participates?
5. What happens start to finish?
6. Before vs after (if a change)?
7. Who owns each responsibility?
8. Where is state stored?
9. What can fail?
10. What is changing / not changing / out of scope?
11. How do we know it works?
