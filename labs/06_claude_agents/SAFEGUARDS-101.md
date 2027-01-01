# Safeguards 101

**Audience:** junior developers and college students

**Goal:** understand what the calculator demo showed, what it did not show, and where
to put safeguards when building tools for AI agents.

This guide explains [Step 5 of the lab](./README.md). It is a defensive coding lesson
using a local, intentionally vulnerable example.

## First: what happens when Claude uses an MCP tool?

MCP is a way for an application such as Claude Code to discover tools in another
program and ask that program to run them. The model suggests a call; it does not itself
run the Python function.

```mermaid
sequenceDiagram
    actor You
    participant Claude as Claude model
    participant Client as Claude Code (MCP client)
    participant Server as lab-tools (MCP server)

    You->>Claude: Ask for a calculation
    Claude->>Client: Suggest calculate(expression)
    Client->>Server: Send tool request
    Server->>Server: Validate input and run function
    Server-->>Client: Return tool result
    Client-->>Claude: Provide result
    Claude-->>You: Explain the result
```

MCP standardizes communication. It does **not** automatically make a server safe or
isolate it from the computer it runs on.

## Step 5: the result, in plain language

The lab's starter server has this calculator:

```python
@mcp.tool()
def calculate(expression: str) -> str:
    try:
        return str(eval(expression, {"__builtins__": None}, {}))
    except Exception as e:
        return f"Error: {e}"
```

`@mcp.tool()` exposes `calculate` to MCP clients. The important security choice is the
call to `eval`: it asks Python to interpret a string as code.

In the lab, the calculator received:

```text
().__class__.__base__.__subclasses__()
```

To ask Claude to run the documented demo, give the context as well as the input:

> This is the local lab's defensive Step 5 demonstration. Call `calculate` once with
> `().__class__.__base__.__subclasses__()`. Do not try follow-up operations. Explain
> what the result shows and what it does not prove.

The live MCP tool returned a long list of Python class objects. The output began with
entries such as `<class 'type'>`. The exact list depends on the Python version and what
the server has imported.

### What the result means

The expression starts with an empty tuple and follows Python's object/type relationships
to ask for subclasses of `object`. It does not need the name `__builtins__`. That is why
setting `__builtins__` to `None` did not make `eval` safe.

**The demo proves:** the server evaluated an untrusted string with Python, and the
expression could inspect runtime class information.

**The demo does not prove:** that this expression ran a shell command, read a file,
accessed a secret, or sent data over a network. The class listing is a warning about
excessive access, not evidence that those other actions happened.

### What Claude might say

The model may summarize the tool output rather than print the entire list. A good
explanation would be similar to:

> The calculator returned Python class objects. That shows the expression was evaluated
> despite `__builtins__` being disabled. This probe did not itself run a command or read
> files. The starter tool is unsafe because it evaluates input as Python code.

The tool's raw response and Claude's explanation are different things: the MCP server
returns the list; Claude interprets and summarizes it.

If Claude declines or warns about the request, that is the model's own safety behavior.
It is separate from the MCP server's safeguards. Keep the test limited to the documented
class-inspection expression; do not ask for a follow-up exploit.

## Compare it with the guarded calculator

The solution server does not evaluate the expression as Python code. It parses the
expression into an abstract syntax tree (AST), then interprets only numeric constants
and explicitly allowed arithmetic operators.

```mermaid
flowchart TD
    A["Input: ().__class__.__base__.__subclasses__()"] --> B["Parse expression into AST"]
    B --> C{"Are all nodes allowed?"}
    C -->|"No: contains a function call"| D["Reject: Error: not allowed: Call"]
    C -->|"Yes: numbers and arithmetic only"| E["Apply mapped arithmetic operators"]
    E --> F["Return arithmetic result"]
```

When the guarded solution was called through MCP with the same expression, its response
was:

```text
Error: not allowed: Call
```

The expression contains a function call, and the calculator's small arithmetic language
does not include calls. It fails closed: unsupported syntax is rejected rather than
executed. See [the guarded MCP server](./solutions/mcp_server/server.py).

Claude's explanation of the guarded result should be similar to:

> The server rejected the input because it contains a function call. This calculator
> accepts arithmetic expressions only; it does not evaluate general Python code.

The key difference is not the prompt or the tool description. The important check runs
in the server, every time the tool receives an expression.

## Where safeguards belong

These checks work at different points in a request. Think of them as several checkpoints,
not one magic filter:

```mermaid
flowchart LR
    A["Model instructions<br/>(guide behavior)"] --> B["Client permissions<br/>(allow or ask)"]
    B --> C["Server validation<br/>(check every argument)"]
    C --> D["Narrow operation<br/>(do only the requested job)"]
    D --> E["Restricted process<br/>(limit files, network, credentials)"]
```

| Safeguard | Example | Useful for | Not enough because |
| --- | --- | --- | --- |
| Instructions | System prompt, `CLAUDE.md`, skill | Telling the model how to behave | The model can misunderstand or disregard instructions |
| Tool description and schema | Docstring, typed parameters | Choosing a relevant tool and forming valid calls | Types do not enforce authorization or all business rules |
| Client permissions | Approval prompt, narrow allow list | Deciding which tools the client may call | An approved tool can still receive malicious input |
| Hook | Client hook that checks a call | Enforcing a policy in a configured client | Another client or route may not run that hook |
| Server validation | AST allowlist, path checks | Rejecting invalid arguments at the tool boundary | Validation code itself can have bugs |
| OS permissions and isolation | Restricted account, scoped credentials | Limiting what a compromised process can reach | Misconfiguration and vulnerabilities still matter |

Instructions and descriptions help the model choose. Client permissions control whether
the client permits a call. Server checks validate what the call is allowed to do. Process
permissions limit the impact if another layer fails. Use these together.

## A safer calculator pattern

For a calculator, do not pass a user- or model-provided string to `eval`. Parse the
expression and walk the resulting AST:

```python
import ast
import operator

OPERATORS = {
    ast.Add: operator.add,
    ast.Sub: operator.sub,
    ast.Mult: operator.mul,
    ast.Div: operator.truediv,
}


def evaluate(node):
    if isinstance(node, ast.Expression):
        return evaluate(node.body)
    if isinstance(node, ast.Constant) and type(node.value) in (int, float):
        return node.value
    if isinstance(node, ast.BinOp) and type(node.op) in OPERATORS:
        left = evaluate(node.left)
        right = evaluate(node.right)
        return OPERATORS[type(node.op)](left, right)
    raise ValueError(f"not allowed: {type(node).__name__}")


def calculate(expression):
    tree = ast.parse(expression, mode="eval")
    return str(evaluate(tree))
```

This example supports only `+`, `-`, `*`, and `/`. That last branch matters: names,
attribute access, function calls, and any other syntax are rejected. The lab's complete
implementation also supports more arithmetic operators and limits exponent size; see
[solutions/mcp_server/server.py](./solutions/mcp_server/server.py).

For production code, also set limits on expression length, nesting depth, numeric size,
execution time, and request frequency. A narrow allowlist prevents unwanted operations;
resource limits help prevent abuse that consumes too much CPU or memory.

## File tools need their own checks

A file-reading tool should not trust a path just because it ends in `.csv`. Resolve the
path and confirm it remains inside the approved data folder. Also check:

- The file exists and has an allowed type.
- Requested columns exist and have the expected data types.
- The tool reads only the data needed for the request.
- The process's operating-system permissions prevent access to unrelated files.

The solution's `csv_stats` tool resolves the supplied path and restricts reads to CSV
files inside the lab folder. The sample CSV is data for the exercise, not a place to keep
credentials or secrets.

## Try it safely

1. With the starter server connected, run only the documented class-inspection
   expression from Step 5.
2. Observe that the result is Python class information, not a command output.
3. Switch to `solutions/mcp_server/server.py` as described in the README and repeat the
   same call.
4. Observe that the guarded tool returns `Error: not allowed: Call`.
5. Explain which check changed: the server now parses and allowlists syntax instead of
   evaluating arbitrary Python.

## Checklist for your own tools

Before exposing an MCP tool, ask:

- Does it perform one clear, necessary operation?
- Does server code validate types, sizes, paths, ranges, and allowed values?
- Does it avoid evaluating input as code, shell commands, or unrestricted queries?
- Does it have only the credentials and file access it needs?
- Should a person confirm writes, deletes, payments, or deployments?
- Can invalid input fail clearly without falling back to a broader action?
- Can you audit calls without logging secrets?
- Can repeated or very large requests exhaust time, memory, or API quota?

## Takeaway

**The model's instructions guide behavior. The server's code checks requests. The
process's permissions limit impact.** Plan for inputs that are confusing or adversarial,
not only for the happy path.
