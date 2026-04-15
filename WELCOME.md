# 🎮 Welcome to Soc Ops!

Welcome to the **VS Code GitHub Copilot Agent Lab** workspace! You're now running the **Soc Ops** application — a fun, interactive Social Bingo game built with .NET 10 and Blazor WebAssembly.

---

## 🚀 What You've Just Set Up

✅ **Environment Ready!**
- ✨ .NET 10 SDK installed and verified
- 📦 Build system functional
- 🌐 Dev server running on `http://localhost:5166`
- 💻 Application live in your browser

---

## 🎯 What is Soc Ops?

**Soc Ops** is a Social Bingo game designed for in-person mixers and events:

- 👥 **Meet New People:** Find participants who match bingo questions
- 🎯 **Get 5 in a Row:** Complete horizontal, vertical, or diagonal lines
- 🎮 **Interactive Gameplay:** Click squares, track matches, and celebrate BINGO!

**Tech Stack:** C# | .NET 10 | Blazor WebAssembly | Interactive UI Components

---

## 🗂️ Project Structure

```
📁 SocOps/
├── 📄 Program.cs              ← Application entry point
├── 📁 Components/             ← Razor components
│   ├── BingoBoard.razor       ← Main game board
│   ├── GameScreen.razor       ← Game interface
│   └── StartScreen.razor      ← Welcome screen
├── 📁 Pages/
│   └── Home.razor             ← Main page
├── 📁 Services/               ← Game logic
│   ├── BingoGameService.cs    ← Game state management
│   └── BingoLogicService.cs   ← Bingo detection
└── 📁 Data/
    └── Questions.cs           ← Bingo question library
```

---

## 📚 Your Learning Path

This is an **Agent Lab Workshop** with 4 progressive parts:

| Part | Topic | Time | Learn |
|------|-------|------|-------|
| **01** | Setup & Context Engineering | 15 min | How to teach AI about your codebase |
| **02** | Design-First Frontend | 15 min | Let AI redesign the UI creatively |
| **03** | Custom Quiz Master | 10 min | Create custom quiz themes with AI agents |
| **04** | Multi-Agent Development | 20 min | Build features with TDD and design agents |

👉 **Start:** Open `workshop/00-overview.md` or `workshop/GUIDE.md` to begin!

---

## 🎮 Play the Game Right Now

Your app is running! Here's what you'll see:

1. 🎯 **Start Screen:** Click "Play" to begin a new game
2. 🎲 **Bingo Board:** 5×5 grid with random social prompts
3. 👊 **Click Matches:** Mark people you meet who match each prompt
4. 🎉 **Get BINGO:** Complete 5 in a row to win!
5. 🔄 **Play Again:** Reset and play another round

### Example Questions:
- "Visited 3+ countries"
- "Has a pet"
- "Speaks more than 2 languages"
- "Works with AI/ML"
- "Recently learned something new"

---

## 🛠️ Quick Commands

```bash
# Build the project
dotnet build SocOps/SocOps.csproj

# Run the dev server (already running!)
dotnet run --project SocOps/SocOps.csproj

# Navigate to the app folder
cd SocOps

# View the live app
# → Browser: http://localhost:5166
```

---

## 💡 Next Steps

1. **Play a Game** → Click the browser window to try Soc Ops
2. **Explore the Code** → Check out `SocOps/Components/` to see Razor components
3. **Read the Lab Guide** → Open `workshop/GUIDE.md` for the full learning path
4. **Open Agent Mode** → VS Code chat with GitHub Copilot ready for your questions
5. **Start Building** → Follow the workshop to enhance the game!

---

## 🎓 Key Takeaways

By the end of this workshop, you'll understand:

- How to set up **context** so AI understands your project
- How to use **agentic primitives** for smarter coding
- How to do **design-first development** with AI
- How to apply **test-driven development** with AI agents

---

## ❓ Need Help?

- 📖 **Workshop Guide:** `workshop/GUIDE.md`
- 📚 **Lab Steps:** `workshop/00-overview.md` through `05-complete.md`
- 🌐 **Online Docs:** https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/
- 💬 **Copilot Chat:** Open VS Code chat panel and ask questions!

---

## 🎉 Ready?

Your environment is **fully set up and ready to go!** 

**Next:** Open the workshop guide and start learning with GitHub Copilot.

Happy coding! 🚀

---

*Soc Ops | VS Code GitHub Copilot Agent Lab | Duration: ~1 hour | Level: Intermediate*
