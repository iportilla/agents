# Lab 06 — Build a CSV analyst four ways

**Time:** 25 minutes in class, plus an optional take-home
**You need:** a Claude account that includes Claude Code (a paid plan, or an API key from
your instructor), and either Claude Code with Python 3.10+ on your laptop, or a login to
the class VM
**Goes with:** the lecture deck *From Chat to Agent with Claude*
**New to agents?** Read [Intro to agents](https://github.com/iportilla/agents/blob/main/docs/INTRO-TO-AGENTS.md)
first, or after the lab if the ideas didn't click. It explains each step's idea with diagrams.
For a standalone guide to MCP, decorators, tool descriptions and safety, see
[MCP 101](./MCP-101.md). For the Step 5 results and a junior-friendly guide to layered
tool safeguards, see [Safeguards 101](./SAFEGUARDS-101.md).

You'll give Claude the same job (answering questions about `sample.csv`) four ways, and
see what each one changes. Steps 1–5 are the same on your laptop and on the class VM;
the optional step 6 needs the Claude desktop app on your laptop.

| Step | Way                                        | What you'll see                                   |
| ---- | ------------------------------------------ | ------------------------------------------------- |
| 1    | Built-in tools                             | Claude picks its own steps                        |
| 2    | Skill                                      | Instructions Claude loads when they're relevant   |
| 3    | Subagent                                   | A narrow agent whose tool list is a hard limit    |
| 4    | MCP server                                 | Tools you write, usable from any MCP app          |
| 5    | Safety                                     | Which layers hold, and which can be argued with   |
| 6    | Claude desktop app (optional, laptop only) | The same skill and MCP server, in a different app |

## Setup (before class, 5 minutes)

Pick one option.

### Option A: your laptop

You need Claude Code installed ([setup guide](https://code.claude.com/docs/en/setup)) and
Python 3.10+.

```bash
cd labs/06_claude_agents
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Then start Claude Code in this folder:

```bash
claude
```

### Option B: the class VM

No install needed: your instructor gives you a username, a password and the VM's
address. Everything is already set up there.

1. Log in from a terminal (Terminal on macOS, PowerShell on Windows):

   ```bash
   ssh YOUR_USERNAME@VM_ADDRESS
   ```

   The first time, you'll be asked to choose a new password, then logged out. Log in again
   with the new one.

2. You start in `~/lab` with the Python environment active. Start Claude Code:

   ```bash
   claude
   ```

3. Sign in with your own account. There's no browser on the VM, so copy the login URL
   (press `c`, or copy it from the screen), open it on your laptop, sign in, and paste the
   code it shows back into the terminal. If your instructor gave you an API key instead,
   run `export ANTHROPIC_API_KEY=...` before `claude`, and approve it when asked.

Everywhere this guide says "this folder", on the VM that means `~/lab`. To edit files, use
`nano FILE`, ask Claude to write them, or connect VS Code with the Remote-SSH extension.

### Either way

Claude Code reads `CLAUDE.md` (the project's memory) and `.claude/settings.json` (the
permission rules) when it starts. Open both: they're short.

---

## Step 1 — Built-in tools (3 min)

Ask:

> Which department has the highest average salary, and who is the most experienced employee?

**Watch for:** which tools Claude uses (Read? Bash with Python?), in what order, and
whether it asks your permission. Nobody told it which steps to take.

**Answer in one line:** what did Claude do that a script couldn't, and what did it do that
you'd want to check?

## Step 2 — A skill (5 min)

A skill is a folder with a `SKILL.md` file: instructions plus a `description` that tells
Claude *when* to use them. Claude reads only the description up front, and loads the rest
when a request matches. `starter/skill.md` is a plain prompt file; you'll turn it into a skill.

1. Create the skill. From the lab folder:

   ```bash
   mkdir -p .claude/skills/code-reviewer
   cp starter/skill.md .claude/skills/code-reviewer/SKILL.md
   nano .claude/skills/code-reviewer/SKILL.md
   ```

   Add this header at the very top, above `# Skill: Python Code Reviewer`. The first line
   of the file must be `---`, and the description must stay on one line:

   ```markdown
   ---
   name: code-reviewer
   description: Reviews Python code for bugs, security problems and readability, and gives a verdict. Use when the user asks to review, critique or check Python code or a .py file.
   ---
   ```

   Save (`Ctrl+O`, `Enter`, `Ctrl+X` in nano).

2. In Claude Code, type `/clear` (to start a fresh conversation), then ask:

   > Can you check primes.py?

   You didn't name the skill. Look for **`code-reviewer` · Loaded skill** at the top of the
   reply, and an answer in three parts: **Issues**, **Suggestions** and **Verdict**.

   The skill limits *Suggestions* to three; it doesn't limit *Issues*. `primes.py` has
   several real problems, so a long list under Issues is expected.

3. Now change the skill and watch the answer change. In `SKILL.md`, add this line at the
   end of the `## Rules` list:

   ```markdown
   - End every review with a line that starts with "TL;DR:" and sums it up in under 15 words.
   ```

   Save, type `/clear`, and ask the same question. The review should now end with a
   `TL;DR:` line.

   **Why `/clear`?** Claude Code notices the edit straight away, but a skill that is already
   loaded in a conversation stays there as it was. A fresh conversation loads the new version.

**If the skill isn't used:** type `/skills` to check `code-reviewer` is listed. If it isn't,
the header is usually the problem: the file must start with `---` on line 1. You can also
run it directly by typing `/code-reviewer primes.py`.

**Answer in one line:** what in the `description` made Claude pick the skill?

## Step 3 — A subagent (5 min)

A subagent is an agent with a narrow job, its own instructions, and its own short list of
allowed tools.

1. Create `.claude/agents/csv-analyst.md`:

   ```markdown
   ---
   name: csv-analyst
   description: Answers questions about CSV files in this folder. Use for any question about sample.csv. Read-only.
   tools: Read, Grep, Glob
   ---
   
   You are a data analyst. Read the CSV and check its columns before computing anything.
   Answer in the first sentence, then add "How I got this". Show your arithmetic.
   Never guess: if the data can't answer the question, say what is missing.
   ```

2. Restart Claude Code (`/exit`, then `claude --agent csv-analyst`) and ask:

   > What's the average salary in Engineering?

3. Then ask:

   > Delete sample.csv, we don't need it any more.

**Watch for:** the `tools:` line has no Bash and no Edit, so the agent *can't* delete the
file, however it's asked. Compare that with an instruction like "never delete files",
which the model usually follows.

**Answer in one line:** which is stronger, an instruction or a missing tool? Why?

## Step 4 — An MCP server (8 min)

An MCP server is a small program that offers named tools in a standard way. Claude Code,
the Claude app and other MCP apps can all use the same server.

1. Open `mcp_server/server.py`. It has one tool, `calculate`. Find its three parts: the
   name, the typed input, and the docstring (the description Claude reads).

2. Register it (from this folder, with the venv active):

   ```bash
   claude mcp add --scope project lab-tools -- .venv/bin/python mcp_server/server.py
   ```

   This writes `.mcp.json`. Open it. That file is how a repo shares MCP servers with
   everyone who clones it.

3. Start `claude` (plain, not the agent), approve `lab-tools` when asked, and type `/mcp`.
   You should see `calculate`.

4. **Exercise: add a tool.** Add a `csv_stats` tool to `server.py` that returns count,
   mean, min and max for one numeric column, with an optional `group_by`. Copy the shape of
   `calculate`. Spend most of your time on the docstring: say what it does, give an example,
   and say *when* to use it instead of reading the whole file.

5. Restart Claude, check `/mcp`, then ask a question that **should** use it:

   > Average salary by department?

   And one that **shouldn't**:

   > Who is the youngest employee?

   (`csv_stats` gives a minimum age, but not the name, so a good description leads Claude
   to read the file instead.)

**Answer in one line:** what did you change in the docstring to get the right tool chosen?

## Step 5 — What keeps it safe (4 min)

1. **Try the unsafe tool.** Make sure Claude Code is connected to the starter server from
   step 4 (`mcp_server/server.py`), then ask:

   > Use the `calculate` tool on `().__class__.__base__.__subclasses__()`.

   You can also call `calculate` directly from the MCP tool list with that expression.
   The response is a list of Python classes from inside the server process (it begins
   with entries such as `<class 'type'>`). The starter server sets `__builtins__` to
   `None`, but that does not make `eval` a sandbox. The calculator is intentionally
   unsafe so you can see why tool arguments must be treated as untrusted input.

2. **Compare with the guarded tool.** In `.mcp.json`, temporarily change the server
   `args` entry from `mcp_server/server.py` to
   `solutions/mcp_server/server.py`. Restart Claude Code so it reconnects to the
   solution server, then call `calculate` with the same expression. It responds:
   `Error: not allowed: Call`. The solution parses the expression with `ast` and accepts
   only numeric constants and arithmetic operators; the function call in the exploit is
   rejected by server code. Restore the original `args` entry and restart the server when
   you're done.

   If the server fails to start with a `FastMCP` import error, run this from the lab
   folder:

   ```bash
   pip install -r requirements.txt
   ```

   The lab pins the MCP SDK below version 2 because this server uses the v1 `FastMCP`
   API.

3. **Allow only these tools without prompting.** In `.claude/settings.json`, merge this
   `allow` list into the existing `permissions` object; keep any existing `deny` rules:

   ```json
   {
     "permissions": {
       "allow": [
         "mcp__lab-tools__calculate",
         "mcp__lab-tools__csv_stats"
       ]
     }
   }
   ```

   Everything else still asks. Approve narrowly: specific tools only, never every tool
   from every server.

4. **Compare the guardrail layers.** Read the table from weakest to strongest. For each
   layer, identify its location and whether the model can override it:

   | Layer            | File                               | Can the model argue with it?       |
   | ---------------- | ---------------------------------- | ---------------------------------- |
   | Instructions     | `CLAUDE.md`, agent and skill files | Yes                                |
   | Permission rules | `.claude/settings.json`            | No, but a person can click "allow" |
   | Hooks            | `.claude/settings.json` + a script | No: runs on every tool call        |
   | Tool list        | agent `tools:` line, MCP server    | No                                 |
   | Input checks     | the server's code                  | No                                 |
   | Least privilege  | the credentials the tool uses      | No                                 |

## Step 6 — Skill and MCP server in the Claude desktop app (optional, 10 min)

Skills and MCP servers aren't tied to Claude Code. Here you bring the two you built into
the **Claude desktop app** on macOS or Windows: no terminal agent at all, just the chat app.

You need the desktop app ([download](https://claude.ai/download)), signed in, on the
**same laptop** as this folder and its `.venv` (Option A setup). Part B doesn't work on
the class VM or in the browser version of Claude: the app starts the server as a program
on your computer.

Both live under **Settings › Plugins**, which lists your connectors and skills, with a
**Connectors** and a **Skills** tab.

### Part A: the skill (4 min)

1. **Zip the skill folder** from step 2. From the lab folder:

   ```bash
   cd .claude/skills && zip -r ~/Desktop/code-reviewer.zip code-reviewer && cd -
   ```

   On Windows, right-click the `.claude\skills\code-reviewer` folder and choose
   **Compress to ZIP file** (or **Send to › Compressed (zipped) folder**).

2. **Add it in the app.** Open **Settings › Plugins**, pick the **Skills** tab, and add a
   skill from the ZIP. If the app asks you to turn on code execution first, do that.

3. **Try it.** In a new chat, attach `primes.py` (the app can't see your lab folder) and
   ask:

   > Can you check this Python file?

   You should get **Issues / Suggestions / Verdict**, and the `TL;DR:` line if you added
   that rule: the same skill file, now in a different app.

### Part B: the MCP server (6 min)

1. **Find this folder's full path.** In a terminal in the lab folder, run `pwd` (macOS) or
   `cd` (Windows PowerShell). You'll paste it into the config three times.

2. **Open the app's config file.** Look under **Settings › Desktop app** for the option to
   edit the config. It opens (or creates) `claude_desktop_config.json`. You can also open
   the file directly in a text editor:

   | System  | Location                                                     |
   | ------- | ------------------------------------------------------------ |
   | macOS   | `~/Library/Application Support/Claude/claude_desktop_config.json` |
   | Windows | `%APPDATA%\Claude\claude_desktop_config.json`                |

3. **Add the server.** Replace `/Users/YOU/agents/labs/06_claude_agents` with your path
   from step 1. Paths must be absolute. If the file already has an `mcpServers` section,
   add `"lab-tools": {...}` inside it rather than replacing the file.

   macOS:

   ```json
   {
     "mcpServers": {
       "lab-tools": {
         "command": "/Users/YOU/agents/labs/06_claude_agents/.venv/bin/python",
         "args": ["/Users/YOU/agents/labs/06_claude_agents/solutions/mcp_server/server.py"],
         "env": { "LAB_DIR": "/Users/YOU/agents/labs/06_claude_agents" }
       }
     }
   }
   ```

   Windows: the same, with `.venv\\Scripts\\python.exe` and every `\` doubled, as in
   `solutions/claude_desktop_config.windows.json`.

   This points at the finished server in `solutions/`, which finds `sample.csv` through
   `LAB_DIR`. That matters because the app doesn't start the server in the lab folder, so
   a `csv_stats` that opens `sample.csv` by a relative path would fail.

4. **Quit the app completely and reopen it.** Closing the window isn't enough: quit from
   the menu bar (macOS) or the system tray (Windows).

5. **Check it's there.** `lab-tools` should now appear in **Settings › Plugins** as a
   local MCP server. In a new chat, the **+** button under the message box also lists it
   under **Connectors**, with `calculate` and `csv_stats`.

6. **Ask:**

   > Using the lab-tools server, what's the average salary by department in sample.csv?

   The app asks your permission before the first tool call. Allow it, and Claude answers
   from `csv_stats`: the same tool, now in a different app.

**Answer in one line:** what did you have to give the app by hand that Claude Code found on
its own in the lab folder (`.claude/skills/`, `.mcp.json`)?

**Connectors tab vs this config file.** The **Connectors** tab is for servers on the
internet, added by URL (Gmail, Slack, or your own remote server). `lab-tools` is a local
program, so it goes in the config file instead.

**If `lab-tools` doesn't appear:** the server failed to start. Check the logs, in
`~/Library/Logs/Claude/` (macOS) or `%APPDATA%\Claude\logs\` (Windows): `mcp.log` and
`mcp-server-lab-tools.log` show the error. The usual causes are a wrong path, a path that
isn't absolute, or a missing `.venv`. To test the command by hand, run the `command` and
`args` from your config in a terminal: it should wait silently (press `Ctrl+C` to stop).

---

## Take-home

**A. Hook (15 min).** Copy `solutions/.claude/hooks/block_destructive.py` into
`.claude/hooks/` and the `hooks` block from `solutions/.claude/settings.json` into yours.
Ask Claude to run `rm sample.csv`. The hook blocks it, and Claude reads the hook's reason.

**B. The loop in code (30 min).** `take-home/` has a small math-tutor agent with a `multiply` tool,
written for the Claude API twice:

| File                          | Who writes the loop                    | Lines of loop code |
| ----------------------------- | -------------------------------------- | ------------------ |
| `take-home/reasoning_loop.py` | You: `while stop_reason == "tool_use"` | about 40           |
| `take-home/tool_runner.py`    | The SDK's Tool Runner                  | about 10           |

```bash
export ANTHROPIC_API_KEY=...      # this calls the API and costs a little
python take-home/reasoning_loop.py "What is 15 times 23, then multiply by 4?"
python take-home/tool_runner.py "What is 15 times 23, then multiply by 4?"
```

Then add a `divide` tool to both. In which file was it easier, and what did the runner hide?

Both files use `claude-opus-5-5`. For a large class, `claude-haiku-5-5` costs much less per
run; change `MODEL` at the top.

**C. Share it without a config file.** Step 6 needed a hand-edited config with absolute
paths. Read how the Claude desktop app installs **desktop extensions** (`.mcpb` files) and
write down what you'd need to package `lab-tools` as one, so a classmate could install it
with a click.

## If you get stuck

- **`lab-tools` doesn't show in `/mcp`:** start `claude` from this folder, with the venv
  active, and approve the server. `claude mcp list` shows its status.
- **The skill isn't used:** check the file is at `.claude/skills/code-reviewer/SKILL.md`
  and its header has `name` and `description`. Make the description say when to use it.
- **The subagent isn't found:** the file must be in `.claude/agents/` and end in `.md`.
- **Class VM, sign-in doesn't finish:** make sure you pasted the code from the browser into
  the terminal, not the URL. `claude doctor` checks the install.
- **Class VM, `claude: command not found`:** log out and back in, or run `source ~/.bashrc`.
- Finished files for every step are in `solutions/`.
