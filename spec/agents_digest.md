# Scrooge: the rules to keep in mind (from `scroogec_fast --init`)

<!-- scrooge-digest v2.29 -->
This file is read by your coding agent at every request and again after its context is compacted. It holds the rules most often broken; everything else is in the repository's documentation, in this order: `spec/scrooge_cheatsheet.md` (one screen), `spec/scrooge_spec.md` Part I (the rules), `spec/scrooge_skill.md` (the method).

**After your context is compacted, read `spec/scrooge_cheatsheet.md` again before the next edit.** What you read at the start is gone by then.

1. **Stack effect.** `#name ( a:Int b:Int -- c:Int ) body end` takes 2 values and leaves 1: the body's net effect must be -1. Every mention of a name pushes it again: `x x *` is x squared, `x x x *` leaves two values. An ArityMismatch lists the depth at the end of each line: the first line whose depth is not what you meant is the bug (`--stack WORD FILE` shows it).
2. **Loops carry values by name.** A loop body is net 0. A value kept from one trip to the next is named after the index and the body leaves its next value: `0 10 [times| i sum | sum i + ]` leaves 45; `0 lo hi [for| i sum | sum i + ]`. A body that takes an unnamed value from below the loop is an error.
3. **Branches.** `flag cond [ t ] else [ e ]`: both branches have the same net effect; with no `else`, the branch is net 0. There is no `if`, `?` or `end` for a branch.
4. **Argument order.** The container comes first and the value last, in every word: `p i v hwrite`, `v x vec_push`, `d k v dict_set`, `rec v Rec_field_set`.
5. **Labels.** A call with 4 or more inputs labels every argument with its parameter name, or passes a name equal to it: `p :ptr 0 :index 5 :value hwrite`. `--lookup NAME` gives the parameter names.
6. **Each file `use`s what it calls.** A word of a module or lexicon is visible only in files whose own `use` lines name it: when the message says "add: use \"x\" to f.sg", add that line to that file.
7. **Types.** Int and Float never mix (`to_float`, `to_int`); a Ptr has no arithmetic; an `#enum` or `#type` value is not a number. `3` is an Int, `3.0` a Float.
8. **Look words up before using them:** `scroogec_fast --lookup NAME...`, `--apropos TERMS` (the library has vec, dict, strings, file, sorting, heaps, hashes: do not write your own). `--explain CLASS` gives a rejection's rule with a corrected example.
9. **Change a word with `--edit FILE`** and its whole new definition on stdin; it is checked and undone if it breaks the file. Several words that must change together go in one edit script.
10. **Small words.** One job each, up to about 60 tokens, each with a `#test_` word (`--test FILE`, `--test --deep MAIN`).

## My notes

Add a rule here only after a probe shows it: a program of 3 lines or so that you built and ran (`scroogec_fast -o probe probe.sg && ./probe`). Write the rule with the probe's code and what it printed. A rule you only inferred from a rejection may be wrong, and this file is read at every request: a wrong rule here costs more than a missing one. Correct or delete a rule a later probe contradicts.
