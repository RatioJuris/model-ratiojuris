# model-ratiojuris (`v0.1.0-beta`)

An execution discipline and code-optimization skill for **OpenCode** designed to keep smaller, weaker, and overly verbose reasoning models fast, deterministic, and non-destructive.

## What It Solves
1. **Shell/Batch Abuse:** Enforces Python over fragile Windows `.bat` / PowerShell or complex shell text pipelines.
2. **Workspace Pollution:** Enforces a 3-Tier Execution Router (Native CLI -> Inline `python -c` -> Parameterized temp scripts) so models never dump `test_fix.py` or `temp.py` files into your repository.
3. **Hardcoded One-Off Scripts:** Mandates `argparse` / `sys.argv` parameters on multi-step build, search/replace, migration, and deployment scripts.
4. **Unauthorized Installs:** Blocks silent `pip install`, `npm install`, `winget`, or external SDK downloads without explicit approval.
5. **Infinite Retry Loops:** Enforces a strict **2-Strike Circuit Breaker** before halting and isolating root causes.
6. **Over-Thinking / Under-Coding:** Caps pre-code reasoning and bans lazy `// TODO` or truncated placeholders.

## Repository Structure
```text
model-ratiojuris/
├── .opencode/
│   └── skills/
│       └── model-ratiojuris/
│           └── SKILL.md      # OpenCode Skill Definition (v0.1.0-beta)
├── AGENTS.md                 # Auto-loaded global/project instructions for OpenCode
└── README.md                 # Setup and usage guide
```

## Installation & Usage

### Option 1: Install Globally (All Projects)
Copy the skill folder to your global OpenCode config directory:
```bash
# Linux / macOS
mkdir -p ~/.config/opencode/skills/model-ratiojuris
cp .opencode/skills/model-ratiojuris/SKILL.md ~/.config/opencode/skills/model-ratiojuris/SKILL.md

# Windows (PowerShell)
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode\skills\model-ratiojuris"
Copy-Item ".opencode\skills\model-ratiojuris\SKILL.md" "$env:USERPROFILE\.config\opencode\skills\model-ratiojuris\SKILL.md"
```

### Option 2: Point an OpenCode Agent Directly to This Git Repo
In any workspace or agent prompt, instruct OpenCode:
> Clone or fetch `https://github.com/RatioJuris/model-ratiojuris` and follow `.opencode/skills/model-ratiojuris/SKILL.md` (or `AGENTS.md`) for all execution and coding tasks.
