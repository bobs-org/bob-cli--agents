#gh:gh_bobs-org__bob-cli #fork:gp.f0 Can you now help me make it so the `<ctrl+j>` keymap, when used at
the end of one of these `x`/`x=` capture lines that contains a single work log entry
specification, produces a valid capture afterwards by moving the current work log
specification to its own line? For example, assume I am at the end of a line that
contains the following text in the capture panel:

```
x=build3 2 athena agent
```

If I were to then press `<ctrl+j>` after this feature is implemented, I would expect
this capture to be tranformed to the following:

```
x=build3
- 2 athena agent
-
```

#plan %m:@xlarge