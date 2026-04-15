# Copilot Workspace Instructions

## ✅ MANDATORY Development Checklist

**Before every commit, run:**
```bash
# 1. Lint & Format
dotnet format SocOps/

# 2. Build
dotnet build SocOps/SocOps.csproj

# 3. Test (if tests exist)
dotnet test SocOps/
```

**Verify completion:**
- ✅ No build errors
- ✅ No unused imports or variables
- ✅ No console errors (F12 → Console tab in browser)
- ✅ Code follows C# naming conventions (PascalCase for public members)

---

You are helping develop **Soc Ops**, a Social Bingo game built with Blazor WebAssembly and .NET 10. This is an **educational workshop** teaching context engineering, design-first development, and test-driven development with AI agents.

**Soc Ops** at a glance:
- 👥 Social Bingo game for in-person mixers
- 🎯 Find people matching questions, get 5 in a row to BINGO
- 🛠 Blazor WASM + .NET 10 with event-driven state management
- 📚 Multi-part workshop with specialized agents for TDD, design, and custom themes

When helping, **teach the *why***, not just the *what*.

---

## 📁 Project Structure

```
SocOps/
├── Components/        # BingoBoard, BingoSquare, GameScreen, StartScreen, BingoModal
├── Models/            # BingoSquareData, BingoLine, GameState
├── Services/          # BingoGameService (state mgmt), BingoLogicService (BINGO detection)
├── Data/              # Questions.cs (quiz content)
├── Pages/             # Home.razor (main page)
├── Layout/            # MainLayout, NavMenu
├── Program.cs         # DI & bootstrap
└── wwwroot/css/       # Custom utility classes (no external framework)
```

**Key Pattern**: Event-driven state management via `BingoGameService.OnStateChanged` event.

---

## 🛠️ Development

### Commands
```bash
dotnet build SocOps/SocOps.csproj         # Build
dotnet run --project SocOps                # Dev server (port 5166)
dotnet format SocOps/                      # Format code
```

### Code Style
- **Types/Methods/Properties**: `PascalCase`
- **Private fields**: `_camelCase`
- **Async methods**: Suffix with `Async`
- Component directives → Injection → Markup → `@code` block
- CSS: Compose utility classes (no inline styles)

---

## 🎨 Available Agents

| Agent | Purpose |
|-------|---------|
| `/tdd` | Full TDD cycle: write tests→ implement → refactor |
| `/tdd-red` | Write failing tests |
| `/tdd-green` | Implement minimal code |
| `/tdd-refactor` | Optimize code quality |
| `/ui-review` | Design critique & UX feedback |
| `/pixel-jam` | Rapid UI design exploration |
| `/quiz-master` | Custom question themes |

**Instructions**: `css-utilities`, `frontend-design`  
**Prompts**: `setup`, `cloud-explore`

---

## 🎯 Common Tasks

- **New Feature** → `/tdd` to orchestrate full cycle
- **Redesign UI** → `/pixel-jam` for options, then `/ui-review` for critique
- **Add Questions** → `/quiz-master` for custom themes
- **Debug** → F12 browser DevTools, check `.NET output` terminal

---

## 🚀 Quick Start

```bash
# Build
dotnet build SocOps/SocOps.csproj

# Run
dotnet run --project SocOps
# → http://localhost:5166
```

---

## 🤝 When Working with Copilot

- **Be specific**: @mention files, describe desired behavior
- **Reference architecture**: Explain how changes fit existing patterns
- **Use agents**: `/tdd`, `/quiz-master`, `/ui-review` for specialized tasks
- **Ask why**: "Why is this pattern better?"
- **Iterate**: Request alternatives and refinements

---

## 📖 Links

- 🎮 [Play Game](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)
- 📚 [Lab Guide](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/)
- 📋 [Workshop](workshop/) folder (offline guides in EN, PT, ES)

---

**Happy coding! Use Copilot agents to build something amazing. 🚀**
