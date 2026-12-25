# Scrooge: the rules to keep in mind (from `scroogec_fast --init`)

<!-- scrooge-digest v2.31 -->
This file is read by your coding agent at every request and again after its context is compacted. It holds the rules most often broken, gathered from the notes of many coding runs; every `scrooge` example below is built and run by the compiler's tests and prints what follows it. Everything else is in the repository's documentation, in this order: `spec/scrooge_cheatsheet.md` (one screen), `spec/scrooge_spec.md` Part I (the rules), `spec/scrooge_skill.md` (the method).

**After your context is compacted, read `spec/scrooge_cheatsheet.md` again before the next edit.** What you read at the start is gone by then.

1. **Stack effect.** `#name ( a:Int b:Int -- c:Int ) body end` takes 2 values and leaves 1: the body's net effect must be -1. Every mention of a name pushes it again: `x x *` is x squared, `x x x *` leaves two values. An ArityMismatch lists the depth at the end of each line: the first line whose depth is not what you meant is the bug (`--stack WORD FILE` shows it). **One line, one step:** end each line that leaves values for a later line by binding them (`a b - -> [ diff ]`), so every line starts from an empty stack.
2. **Loops carry values by name, and leave them.** A loop body is net 0. A value kept from one trip to the next is named after the index; its start value goes before the count or the bounds, and the body leaves its next value. After `]` the final values are on the stack: bind them (`] -> [ total ]`) or use them. `[find|` takes a count alone and leaves the first index whose test is true, or -1.
```scrooge
0 5 [times| i sum | sum i + ] -> [ total ] total print_int 32 print_char
0 2 5 [for| i acc | acc i + ] print_int 32 print_char
5 [find| i | i 3 = ] print_int 32 print_char 5 [find| i | i 9 = ] print_int 10 print_char
```
Prints `10 9 3 -1`
3. **Branches.** `flag if [ t ] else [ e ]`, where flag is a **Bool**: a comparison, `and` `or` `not`, `true` `false`. A number is not a Bool (`n 0 !=`) and a Bool is not a number (`flag bool_to_int` is 1 or 0). Both branches have the same net effect; with no `else`, the branch is net 0, and `flag not if [ b ]` runs b when flag is false. `if` is the only branch word (no `cond`, `when` or `unless`), and a branch ends with its `]` (no `then`, `?` or `end`).
4. **A frame takes its values off the stack.** `-> [ x y ]` pops two values; a word that must leave them pushes them again by name.
```scrooge
#pair_of ( -- a:Int b:Int ) 3 4 -> [ x y ] x 10 * y end
pair_of -> [ a b ] a print_int 32 print_char b print_int 10 print_char
```
Prints `30 4`
5. **Argument order.** The container comes first and the value last, in every word: `p i v hwrite`, `v x vec_push`, `d k v dict_set`, `rec v Rec_field_set`. A field word consumes its record, so a field changed from its own value takes the record twice:
```scrooge
#record P a Int 1 0 end
#bump ( p:P -- ) p p P_a 1 + P_a_set end
P_new -> [ p ] p bump p bump p P_a print_int 10 print_char
```
Prints `2`
6. **Labels** are optional. Label an argument where the order is easy to get wrong (several inputs of one type), with its parameter's name (`--lookup NAME` gives them), or pass a name equal to it. A label checks the value just before it and never moves it: write the values in the parameter order. A word reference (`'w`) takes no label. A computed argument takes its label after the computation (`0 1 + :start`).
```scrooge
use "bytes"
"a,b" bytes_from_block -> [ data ]
data 0 :start 3 :stop 44 :ch bytes_find print_int 10 print_char
data 0 1 - 1 + :start 1 2 + :stop 44 :ch bytes_find print_int 10 print_char
```
Prints `1 1`
```scrooge
use "bytes"
"a,b" bytes_from_block -> [ data ]
data 3 :stop 0 :start 44 :ch bytes_find print_int 10 print_char
```
Rejected: `ArgumentLabel`
7. **Each file `use`s what it calls.** A word of a module or lexicon is visible only in files whose own `use` lines name it: when the message says "add: use \"x\" to f.sg", add that line to that file.
8. **Types and operators.** Int and Float never mix (`to_float`, `to_int`); a Ptr has no arithmetic; an `#enum` or `#type` value is not a number. A Bytes has `bytes_len`, a Block (string) `block_len`. The remainder is `mod`. `and` and `or` are logical and take both sides already computed: guard a read with `and_then [ ]`.
```scrooge
#safe ( n:Int -- f:Bool ) n 0 > and_then [ 10 n / 1 > ] end
0 safe bool_to_int print_int 32 print_char 5 safe bool_to_int print_int 32 print_char 17 5 mod print_int 10 print_char
```
Prints `0 1 2`
9. **Arrays and names.** `ints_new` and `bytes_new` make a fixed length with every element 0; an index at or past the end stops the program. `end`, `dup`, `map` and most primitive names cannot name a value; `min max pair over exp log seed exit trace pow abs sqrt floor rand` can.
10. **Tests.** `got want "msg" expect_eq` compares (no `=` before it); `flag "msg" expect` takes a Bool. A test is `( -- ok:Bool )`. Every check after the first in a `#test_` word ends with `and`.
```scrooge
use "util"
#test_a ( -- ok:Bool ) 1 1 "a" expect_eq 2 2 "b" expect_eq and 3 3 = "c" expect and end
test_a bool_to_int print_int 10 print_char
```
Prints `1`
11. **Look words up before using them:** `scroogec_fast --lookup NAME...`, `--apropos TERMS` (the library has vec, dict, strings, file, sorting, heaps, hashes: do not write your own). `--explain CLASS` gives a rejection's rule with a corrected example. Before changing a word, `--context NAME MAIN`: its text, uses, the signatures it calls, its records and its tests, in one call.
12. **Change a word with `--edit FILE`** and its whole new definition on stdin; it is checked and undone if it breaks the file. Several words that must change together go in one edit script.
13. **Words.** One job each, each with a `#test_` word (`--test FILE`, `--test --deep MAIN`). Split a word where it does two jobs or where that makes it clearer, not to meet a size: `LargeWord` (over 60 tokens) is a hint, not a limit.

## This project

Keep here what this project needs and a compaction would lose, and update it as it changes: how to build and run it; the command line the program must accept and how it will be called, copied from the task; the files and what each holds; what is done and what is next.

A language rule goes here only when a probe shows the rules above or the documentation wrong: a program of 3 lines or so that you built and ran (`scroogec_fast -o probe probe.sg && ./probe`), written with its code and what it printed.
