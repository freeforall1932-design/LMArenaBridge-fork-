# 08 - Tool calling

No native function calling. Schemas go in the system prompt, output is parsed by you, every call is untrusted - the bridge validates the envelope only, never intent.

## Prompt block

    TOOLS
    Emit exactly one fenced block and nothing after it:

    ```tool
    {"name":"read_file","arguments":{"path":"..."}}
    ```

    Available:
    - read_file(path) - file contents
    - write_file(path, content) - overwrite

    One call per turn. Valid JSON only. No tool needed: answer normally.

## Parser rules

See scripts/tool_parser.py.

- Regex the fence, json.loads, validate against a schema
- Fail closed - malformed is a parse error, not a guess
- Reject unknown names, cap argument size
- Require approval for anything that writes or executes
- Never repair a malformed batch, never treat prose examples as calls

## Loop

model -> parse -> validate -> [approval] -> execute -> append tool message -> model

Max 8 iterations per task, then stop and report. A runaway loop burns rate limit fast.

GATE: round-trips a valid call, rejects a malformed one, blocks a write until approved.
