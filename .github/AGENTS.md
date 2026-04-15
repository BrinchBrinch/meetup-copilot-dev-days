# Available Agents & Workflows

## Quick Navigation

- **Add feature with tests?** → `/tdd`
- **Redesign UI?** → `/pixel-jam` or `/ui-review`
- **Create quiz theme?** → `/quiz-master`

---

## All Agents

### `/tdd` — TDD Supervisor
Orchestrates: write tests → implement → refactor. Full feature cycle with testing.

### `/tdd-red` — Red Phase
Write failing tests that define expected behavior.

### `/tdd-green` — Green Phase
Implement minimal code to make tests pass.

### `/tdd-refactor` — Refactor Phase
Optimize code while keeping tests passing.

### `/ui-review` — UI Review
Design critique, layout feedback, accessibility guidance, animation suggestions.

### `/pixel-jam` — Rapid Design
Quick visual exploration, multiple aesthetic options, component redesign.

### `/quiz-master` — Quiz Master
Manage question sets, create themed packs, organize content, localize.

---

## 🔄 Workflow Examples

| Workflow | Steps |
|----------|-------|
| **Feature with TDD** | `/tdd` → red tests → green code → refactor |
| **UI Redesign** | `/pixel-jam` for options → choose → `/ui-review` for refinement |
| **Quiz Theme** | `/quiz-master` → create theme → edit Questions.cs → test |
| **Bug Fix** | `/tdd` describe bug → `/tdd-red` reproduce → `/tdd-green` fix |

---

## 💡 Tips

- **Be specific**: "Use TDD to add a score tracker with localStorage persistence"
- **Reference files**: @mention components: "Update @BingoBoard.razor"
- **Iterate**: Ask for alternatives, improvements, comparisons
- **Context matters**: Explain constraints, affected components, desired behavior

---

## 📚 Related

- [CSS Utilities](./instructions/css-utilities.instructions.md)
- [Frontend Design](./instructions/frontend-design.instructions.md)
- [Main Instructions](./copilot-instructions.md)

**Start with an agent above! 🚀**
