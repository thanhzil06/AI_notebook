# AI learning
Self-note to learn AI best practices.

---

## Modern Coding Agents
- Claude Code, Codex CLI, Cursor, Windsurf, Gemini Code Assist
- Understand repo structure & context
- Reasoning/Planning first, then implementation
- Plan → apply small step → test → iterate (repo-aware, reviewable edits)

## AI usage in Bosch
- GitHub Copilot: Assists with coding in VS Code, including code review, unit test generation, and tasks using custom skills such as Diagram Design and PMT Solution Develop.
- Gemini: Helps brainstorm technical solutions, compare approaches, and summarize documents.
- Claude: Helps analyze detailed requirements, review source code, and explain complex logic.
- Microsoft Copilot: Creates PowerPoint presentations, summarizes information from internal Bosch sources, and drafts documents.
- MosAIc Foundry: Provides plugins and reusable skills that teams can install and use with GitHub Copilot in VS Code.
- DevFlow: Runs engineering workflows using reusable toolboxes. For example, the PMT toolbox analyzes a change request, refines its requirements, and generates a draft epic.

## The Mindset Shift
- Build systems that solve problems
- Shift from coder → architect
- AI learns from your repo and suggests solutions; you guide and control
- Your new responsibilities:
  - Define the problem clearly
  - Refine context carefully 
  - Review changes thoroughly
  - Enforce quality gates
- Result: Fewer keystrokes, more impact and fewer typing mistakes

## How LLMs Generate Code
- Tokenization → Probabilities → Decoding
- Output quality depends on:
  - Prompt clarity
  - Refined context
  - Explicit constraints
- Temperature controls creativity vs safety
- Outputs can vary—build, run, and test to validate

## ✓ General Best Practices:
- Architecting with AI:
  - Decompose tasks → Write acceptance criteria
  - Ask for reasoning/plan first, then for implementation
  - Keep changes smaller and under control
  - Compile, run, manual test, unit tests
  - Treat AI like a junior developer

- Before Code:
  - Clarify your intent, better understand the problem
  - Define constraints
  - Provide relevant context only: files, imports, components, types, etc.

- During Code:
  - Ask for plans first, review then implement
  - Request smaller changes
  - Review small changes, revert early, and iterate

- After Code
  - Review all changes, ask AI to explain
  - Use lint, typecheck, build and test
  - Manual test, unit tests
  - Security review
  - Performance check

> ✓ Workflow: Plan → Implement → Test → Review, i.e., request AI to create a plan, review it, approve or request improvements, do small, focused, reviewable changes.


## Prompt Patterns That Work (for CLI agents)
	• Structure: Role • Context • Task • Constraints • Verification
	• Be explicit about files/scope, runtime/versions, and safety expectations
	• Prefer plan → apply for multi-step work; keep each step small and reviewable
	• Keep outputs focused and actionable; prefer commands or concise status summaries

## Example Prompt (Refactor, File Edits Applied):
	Role: Senior TypeScript engineer.
	Context: Node 20, Jest; repo uses src/ and test/.
	Target: src/auth/token.ts#getUserToken duplicates retry/backoff logic.
	Task: Extract retry/backoff into src/utils/retry.ts and reuse it in getUserToken without changing external behavior.
	Constraints:
		• Keep public signatures stable
		• Do not change unrelated modules
		• Update test/auth/token.spec.ts to cover 429/503 with exponential backoff (max 3 attempts)
	Verification:
		• build passes (Node 20)
		• npm run typecheck
		• npm test -- test/auth/token.spec.ts
	Out of scope:
		• Do not modify unrelated modules or configuration files
				
## Performance Awareness & AI-Assisted Reviews
- AI code often needs optimization — combine performance checks with AI reviews
  - Performance Issues to Watch
  - Inefficient database queries
  - Too many nested loops
  - Blocking I/O operations
  - Memory leaks in handlers

- AI Double-Loop Reviews
  - Ask for risk analysis and efficiency
  - Request missing test cases
  - Generate PR descriptions
  - Review for security, performance, edge cases
  - "Find 3 issues with this code and suggest fixes"
  
> ✓ When creating a PR, ask: "Write a concise PR description from these changes: [summary]"

## References
- [12 Best Practices to use AI in coding in 2026](https://www.questera.ai/blogs/12-best-practices-to-use-ai-in-coding-in-2026)
- [GitHub: AI coding best practices for modern development](https://github.com/kurdin/ai-coding-best-practices-for-modern-development)
- [AI coding best practices in 2025](https://dev.to/ranndy360/ai-coding-best-practices-in-2025-4eel)
