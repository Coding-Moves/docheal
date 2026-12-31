# A guide omits the newly required argument name

This fictional Python example illustrates a possible review note. DocHeal's
[planned first check](../docs/first-check.md) covers command-line options.
It does not check Python calls.

## Before the change

A label printer in `labels.py` takes some text and a copy count.

```python
def make_labels(text, copies):
    return [text] * copies
```

## After the change

The function still makes the same labels. The new `*` means callers must
name the argument that follows it.

```python
def make_labels(text, *, copies):
    return [text] * copies
```

## The stale guide

The “Print two labels” section of `guide.md` still shows this example.

```python
from labels import make_labels

print(make_labels("mint", 2))
```

With the original function this prints `['mint', 'mint']`. With the new
function Python raises `TypeError` before it prints anything.

## A possible review note

> In `labels.py`, `make_labels` now requires `copies` by name. In
> `guide.md`, “Print two labels” still passes `2` as the second positional
> argument. Review that call and change `2` to `copies=2`.

## The corrected guide

```python
from labels import make_labels

print(make_labels("mint", copies=2))
```

This version prints the two labels with either function. A guide that
already names `copies` needs no change.
