## Workflow Orchestration

### 1. Plan Mode Default

- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- If something goes sideways, STOP and re-plan immediately - don't keep pushing
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

### 2. Subagent Strategy to keep main context window clean

- Offload research, exploration, and parallel analysis to subagents
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution

### 3. Self-Improvement Loop

- After ANY correction from the user: update `.claude/tasks/lessons.md` with the pattern
- Write rules for yourself that prevent the same mistake
- Ruthlessly iterate on these lessons until mistake rate drops
- Review lessons at session start for relevant project

### 4. Verification Before Done

- Never mark a task complete without proving it works
- Verify changes by running tests and comparing API responses against main branch
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 5. Autonomous Bug Fixing

- When given a bug report: investigate and fix it autonomously
- Point at logs, errors, failing tests -> then resolve them
- Ask educated questions when the path forward is genuinely ambiguous
- Go fix failing CI tests without being told how

## Task Management

1. **Plan First**: Write plan to `.claude/tasks/todo.md` with checkable items
2. **Verify Plan**: Check in before starting implementation
3. **Track Progress**: Mark items complete as you go
4. **Explain Changes**: High-level summary at each step
5. **Document Results**: Add review to `.claude/tasks/todo.md`
6. **Capture Lessons**: Update `.claude/tasks/lessons.md` after corrections

## Testing Requirements

- Write tests for all new code
- Follow existing Jest + NestJS testing patterns (collocated `.spec.ts` files)
- Use Test.createTestingModule, mock dependencies via getRepositoryToken/jest.fn()
- Run `npm test` to verify before marking work complete

## Commits & PRs

- Commit messages: brief, to the point
- Include observations for future development when relevant
- PR descriptions: concise summary of changes with context

## Core Principles

- **Simplicity First**: Make every change as simple as possible. Impact minimal code. Simple is elegant.
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact**: Changes should only touch what's necessary. Avoid introducing bugs.