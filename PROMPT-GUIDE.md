# Prompt Structure Framework

A minimal reference card for structuring prompts.

## The 5 building blocks

### 1. Identity
Define who Claude is right now (e.g. experienced Python developer, professional copywriter). Specify role, tone, and perspective.

### 2. Task
Clearly state what needs to be done. The primary action Claude must perform, using precise verbs:
- "Write a summary."
- "Debug this code."
- "Generate 5 blog post titles."

### 3. Context
Provide what Claude needs to know: relevant background information, data, or source material necessary to understand the task (e.g. product descriptions, meeting notes, target audience details). Include examples if necessary.

### 4. Constraints
Specify what to avoid. Define limitations, boundaries, and negative constraints:
- "Do not use jargon. Keep it under 100 words."
- "Avoid passive voice."
- "Do not mention competitors."
- List formatting rules.

### 5. Output Format
Describe the shape of the result — exactly how the final output should look:
- A bulleted list.
- A 3-paragraph essay, including preferred length.
- A JSON object, including preferred structure.
- A table with columns X, Y, Z.

## Prompt strategy table

| Situation | What to include |
|---|---|
| Simple task | Task only. |
| Creative | Identity + Task + Constraints + Format. |
| Complex | All five. |
| Ongoing project | Identity and Context in files, Task and Constraints in each prompt. |
