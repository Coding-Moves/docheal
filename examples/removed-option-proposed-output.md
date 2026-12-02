# Proposed output: removed CLI option still in a guide

This is a manually illustrated design example. **DocHeal does not yet implement
this command or produce this output.** It shows the kind of evidence the first
local check should give a maintainer to review.

## Before the code change

`cli.py` at the chosen base revision:

```python
parser.add_argument("--user-name")
```

`guide.md`:

```markdown
Run the command with `--user-name`.
```

## After the code change

`cli.py` at the chosen head revision:

```python
parser.add_argument("--display-name")
```

The guide still contains `--user-name`.

## Proposed finding

```text
possible documentation drift
  removed option: --user-name
  source: cli.py (base revision, line 1)
  guide reference: guide.md (head revision, line 1)
  next step: review whether the guide should be updated
```

This would be evidence for a human review, not proof that the guide is wrong.
A migration document might intentionally mention a removed option. The first
check must not edit the guide, guess a replacement, call a hosted service, or
require an AI key.

## Quiet comparison

If `guide.md` is updated to say `--display-name` in the same change, the
proposed check should report no finding. It should also stay quiet when the old
option remains declared for compatibility.

See [the first-check design](../docs/first-check.md) for the supported input
shape and limits.
