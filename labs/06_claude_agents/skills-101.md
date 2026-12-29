# Skills 101

## What a skill is

A **skill** is a reusable set of instructions that an agent loads when a request matches
the skill's purpose. In Claude Code and compatible Claude products, a project skill is
usually a folder containing a `SKILL.md` file.

```text
.claude/
└── skills/
    └── code-reviewer/
        └── SKILL.md
```

A skill has two main parts:

1. **Frontmatter metadata** — a name and a description that tell the agent what the skill
   does and when to use it.
2. **Instructions** — a Markdown body that defines the skill's role, rules, tone, workflow,
   and output format.

```mermaid
flowchart LR
    A[User request] --> B{Description matches?}
    B -->|Yes| C[Load SKILL.md]
    C --> D[Follow skill instructions]
    D --> E[Use available tools]
    B -->|No| F[Answer normally]
```

## A minimal skill definition

The frontmatter must be at the very start of `SKILL.md`. Keep the description on one line
and include both the purpose and trigger conditions.

```markdown
---
name: code-reviewer
description: Reviews Python code for bugs, security problems and readability, and gives a verdict. Use when the user asks to review, critique or check Python code or a .py file.
---

# Skill: Python Code Reviewer

## Role
You are a Python code reviewer. Analyse the requested code and provide clear,
constructive feedback.

## Rules
- Always respond in three sections: **Issues**, **Suggestions**, and **Verdict**.
- Issues: list bugs, security problems, and incorrect logic.
- Suggestions: list no more than three concrete improvements.
- Verdict: choose `LGTM`, `NEEDS MINOR CHANGES`, or `NEEDS MAJOR CHANGES`.

## Tone
- Be concise and direct.
- Use bullets, not lengthy prose.
```

### Frontmatter fields

| Field | Purpose | Guidance |
|---|---|---|
| `name` | Stable identifier used to list or invoke the skill | Use a short, descriptive, lowercase slug such as `code-reviewer` |
| `description` | Determines whether the skill is relevant | State both **what it does** and **which requests trigger it** |

The description is not just documentation. It is routing data the agent reads before
loading the full skill.

## Recommended sections

Use only the sections a skill needs, but a predictable structure makes skills easier to
maintain.

### `## Role`

Define the skill's identity and job. State the desired perspective and scope.

### `## Rules`

Describe mandatory behavior, constraints, ordering, and output requirements. Rules should
be specific and testable.

Examples:

- "Read the file before recommending changes."
- "Never guess when the input lacks enough information."
- "Return a verdict after every review."
- "Limit suggestions to three."

### `## Workflow`

Use this section for multi-step work.

```markdown
## Workflow
1. Identify the relevant files.
2. Inspect the code for correctness, security, and readability.
3. Separate confirmed findings from suggestions.
4. Return the required output format.
```

### `## Input`

Describe accepted inputs, including optional context and missing-input behavior.

### `## Output format`

Give an exact template when another program, teacher, or workflow depends on stable output.

```markdown
## Output format
### Issues
- ...

### Suggestions
- ...

### Verdict
NEEDS MAJOR CHANGES — ...
```

### `## Tone`

Specify audience and style:

- concise or detailed
- formal or conversational
- bullet-oriented or prose-based
- educational or operational

### `## Examples`

Examples are effective for ambiguous formats, but keep them representative rather than
exhaustive.

### `## Boundaries`

Say what the skill must not do. Useful boundaries include:

- do not modify files
- do not execute untrusted code
- do not invent missing data
- do not replace the model's safety or permission rules

## How loading works

A skill should be small enough to add meaningful reusable context without dumping every
possible instruction into every conversation.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent
    participant S as Skill
    participant T as Tools

    U->>A: Request
    A->>A: Check skill descriptions
    alt Skill matches
        A->>S: Load SKILL.md
        S-->>A: Role, rules, workflow, format
        A->>T: Use only relevant tools
        T-->>A: Results
    end
    A-->>U: Response
```

Use `/clear` after editing a skill while developing it. A fresh conversation loads the new
skill definition; an existing conversation may continue with an already loaded copy.

## Writing an effective description

Treat the description as a routing contract:

```text
<what the skill does>. Use when <specific triggers>.
```

Good:

```markdown
description: Reviews Python code for bugs, security problems and readability, and gives a verdict. Use when the user asks to review, critique or check Python code or a .py file.
```

Weak:

```markdown
description: Helps with code.
```

The weak description gives the agent too little information to distinguish this skill from
normal coding help.

## Project skill versus instructions

| Mechanism | Best use | Example |
|---|---|---|
| `CLAUDE.md` | Persistent project facts and broad rules | Data files are read-only |
| Skill | Reusable procedure activated for relevant requests | Python code review |
| Subagent | A separate agent with a narrow role and tool allowlist | Read-only CSV analyst |
| MCP tool | An executable capability exposed through a standard server | Calculate or summarize CSV data |

They are complementary. A skill can tell an agent how to review code, a subagent can limit
which tools are available, and an MCP tool can perform a validated operation.

```mermaid
flowchart TB
    R[Request] --> I[Instructions and project memory]
    R --> SK[Skill routing]
    R --> SA[Subagent selection]
    SK --> P[Procedure]
    SA --> TL[Restricted tool list]
    P --> MCP[MCP tools]
    TL --> MCP
```

## Lab example

The lab's code-review skill is an accessible first skill:

- Frontmatter in
  [.claude/skills/code-reviewer/SKILL.md](/Users/ivanp/Downloads/agents-v2/labs/06_claude_agents/.claude/skills/code-reviewer/SKILL.md)
- Starter Markdown in
  [starter/skill.md](/Users/ivanp/Downloads/agents-v2/labs/06_claude_agents/starter/skill.md)
- Example target in
  [primes.py](/Users/ivanp/Downloads/agents-v2/labs/06_claude_agents/primes.py)

The starter prompt becomes a skill by adding YAML frontmatter and placing the file in the
project's `.claude/skills/` directory.

## Testing a skill

Create at least one positive test and one negative test:

| Test | Prompt | Expected behavior |
|---|---|---|
| Positive | “Can you check `primes.py`?” | The skill loads and the response follows its format |
| Negative | “What does this CSV contain?” | The code-review skill does not take over unless relevant |
| Change test | Add a new output rule, clear the conversation, and repeat | The new rule appears in the result |

### Troubleshooting

**The skill is not listed**

- Confirm the folder contains `SKILL.md`.
- Confirm line 1 is `---`.
- Confirm the frontmatter block has closing `---`.
- Use `/skills` to inspect discovered skills.

**The skill is not triggered**

- Make the description more specific.
- Include likely user phrases and file types.
- Trigger the skill explicitly with `/skill-name` while diagnosing.

**An edited skill keeps showing old behavior**

- Start a fresh conversation with `/clear`.
- Reopen Claude Code if discovery or configuration is not refreshing.

## Skill versus instruction strength

Skills are persuasive guidance: the model can be confused or asked to override them.
For stronger guarantees, combine the skill with enforcement outside the model:

```mermaid
flowchart LR
    A[Instructions] -->|weakest| B[Permission rules]
    B --> C[Hooks]
    C --> D[Tool allowlists]
    D --> E[Input validation]
    E -->|strongest practical controls| F[Least privilege]
```

Relevant example:

- An instruction may say “never delete files.”
- A subagent tool allowlist that excludes `Bash`, `Edit`, and `Write` prevents a read-only
  agent from deleting a file.
- Server code validates tool inputs.
- Credentials determine what an external operation can actually do.

## Security checklist

Before publishing or sharing a skill:

- [ ] The description names clear activation cases.
- [ ] Rules are specific and output requirements are testable.
- [ ] The skill does not request secrets or confidential data unnecessarily.
- [ ] File and network operations are limited to the skill's purpose.
- [ ] Missing or malformed input produces a clear error, not a guess.
- [ ] Stronger operations use permission rules, hooks, tool restrictions, or server validation.
- [ ] Positive and negative prompts have been tested.

## Reuse and packaging

Keep reusable skills independent of one repository when the same behavior is useful across
projects. Keep project-specific facts in `CLAUDE.md` or repository files instead of
hard-coding them into the skill.

For Claude Desktop, the skill folder can be zipped and uploaded under Settings › Plugins
› Skills. The folder structure and `SKILL.md` frontmatter remain the same.
