# AI_notebook

My prompting template

---

## Role: 
- I'm a DevOps/Backend/Frontend developer who just takes over this source code.

## Context:
- Problem Statement:
- Acceptance Criteria: 

## Action: 
- Review my prompting and name the task.
- Give your reasoning/Outline your approach in a newly generated file named [AI_reasoning]-task.md. Do not update my code yet. 

- First, check and rephrase my prompting in your words and put it inside your generated md file so that I can see if your understand matches mine.
- Second, list down any gap / ambiguities / open points you see if any so I can review and confirm later.

---

- Now review this new prompt and give me your ideas. I will review your feedback.
- Now please update the source code with your suggestion/fix.
- Write a concise PR description from your changes.

## Expectation: 
- First recommend me the best solution in your opinion, then at least two other alternative designs. Compare trade-offs, clarity, and scalability.

- When reading the code during your reasoning, please outline clearly affected components, APIs, methods, functions, data, etc with their current flow and behaviors (what they are doing), and their later behaviors (how they will change).

- Please list any edge cases or risks you might identify during your code review.
