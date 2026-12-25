# Scrooge Language Specification (v2.37)

Scrooge is a postfix, stack-based language written by LLM coding agents and checked statically: a program either passes the checker or is rejected.

This file has two parts:

- **Part I, the rules** (sections 1 to 10): every rule a program needs, each with an example and the error the checker gives when it is broken. Read it once, end to end, before writing code.
- **Part II, the reference** (sections R7 to R10, 11 to 13): every primitive (R7), the library lexicons and their words (R8), the full text of every error class (R9), the reserved words (R10), worked examples (11), file I/O (12) and command-line arguments (13). Look things up here when you need them.

`scroogec_fast --check-only FILE.sg` checks a file; `--explain CLASS` prints the rule behind an error or warning class with an example; `--lookup NAME` gives a word's signature.

# Part I: the rules

## 1. The model and the types

### Postfix

Each token pushes a value or takes values off the top of the stack and pushes its results. There is no precedence and no infix: `3 4 + 2 *` is 14. The operand pushed first is the left one: `a b -` is a - b, `a b /` is a / b, whatever computed a and b. Top-level code after the words runs the program.

```scrooge
3 4 + 2 * print_int
```

### Tokens and comments

- Every token is separated by whitespace, brackets included: write `[ 1 2 3 ]`, never `[1 2 3]`; `30 ]`, never `30]`.
- `{` opens a comment and `}` closes it wherever they appear outside a string, with or without spaces (`1{c}` is 1 and a comment). Comments nest, so braces in comment text must pair: a lone `}` closes the comment early and the rest of the line is code. A comment or string that is never closed is a `ParseError` naming the file, line and column where it opens.

### Literals

- Int: a 64-bit signed integer: `0`, `-7`, hex `0x1f`, binary `0b1011`, optionally with a leading `-` (`-0x10` is -16), up to 64 bits; a 64-bit literal is the bit pattern (`0xffffffffffffffff` is -1). A token such as `0x1g` is not a number (an `UnknownWordError`).
- Character literal: one character between single quotes, its code: `'a'` is 97, `' '` 32; `'\n'` `'\t'` `'\r'` `'\0'` `'\\'` `'\''` are 10, 9, 13, 0, 92, 39. Write `'"'`, `'{'` and `'}'` as 34, 123 and 125 (a quote or brace starts a string or comment for the tools that read the source). `'name`, with no closing quote, is a word reference (section 2).
- Bool: `true` and `false` (since v2.33).
- Float: a 64-bit IEEE double. A literal with a point or an exponent is a Float: `0.0`, `3.14`, `-0.5`, `314e-2`.
- String: `"Hi"` is a Block of character codes, `[ 72 105 ]`. A backslash starts one of the character literal's escapes: `\n` 10, `\t` 9, `\r` 13, `\0` 0, `\"` 34, `\\` 92; any other (`"\d"`, `"\x7f"`) is a `ParseError` naming its line and column (since v2.32; it was the character itself, so `"\d"` was silently `d`). A string may span lines; the line breaks are part of it.

### Types

| Tag | What it is |
|---|---|
| `Int` | 64-bit signed integer |
| `Bool` | `true` or `false`: the result of a comparison and of `and` `or` `not`, and what `if`, `and_then`, `or_else`, `find`, `until`, `while` and `select` take (since v2.33; a flag was an Int). A Bool is not a number and a number is not a Bool: `flag bool_to_int` is 1 or 0, and an Int becomes a Bool by a comparison (`n 0 !=`); `=` between a Bool and a number is a `TypeError`. At run time a Bool is 1 or 0. |
| `Float` | 64-bit double |
| `Scalar` | a number of either kind, for a word that takes both (`print_float`, `abs`) |
| `Block` | an ordered, typed, fixed-shape array or record (a string is one) |
| `Ptr` | opaque handle to heap cells |
| `Bytes`, `Ints`, `Floats` | compact heap arrays (section 7) |
| `File` | opaque handle to an open file or standard stream, made only by `fopen`, taken only by the file primitives |
| `Record`, `Map` | key-indexed record and key-value dictionary structures |
| `Unknown` | any value; made by the stack shufflers (`dup`, `swap`, `rot`, `over`) and by `hread`, `block_get` and the like; bypasses type checks |

Arithmetic on a File, `hread`/`hwrite` through it and `block_get`/`block_set` into it are `TypeError`s. The program adds its own types with `#type`, `#enum`, `#record` and `#struct` (section 5).

### Numbers

- An Int or a Float fits where a Scalar is asked for. A Scalar does not fit where an Int or a Float is (it may be the other kind), and an Int is never a Float or the reverse: convert with `to_float`, `to_int` or `floor`.
- `+ - * / min max` take two numbers of one kind and give that kind (`7 2 /` is the Int 3, `7.0 2.0 /` the Float 3.5). The comparisons take two numbers of one kind and give a Bool. An Int with a Float is a `TypeError`: for a Float x write `x 2.0 *`, not `x 2 *`.
- The remainder `mod`, the bit words, indexes, counts, sizes, loop bounds and flags (`and`, `or`, `not`, a test's result) are Ints.
- A value whose kind the checker cannot know (a heap cell, a Block element) fits anywhere; its kind is checked when the program runs, and there an Int mixed with a Float gives a Float.

Rejected: an Int and a Float in one operation (`TypeError`).

```scrooge-rejected
#scale ( x:Float -- y:Float )
  x 2 *
end
```

## 2. Words

### Definitions and signatures

Define a word with `#name ( inputs -- outputs ) body end`. Every input and output declares its type, either positionally (`#foo ( Ptr Int -- Int )`) or as tagged parameters (`#foo ( src:Ptr i:Int -- d:Int )`). Call a word by its bare name, no `#`. Words may be defined in any order: a word can call one defined later, and two words can call each other; there are no forward declarations.

- The tags are exactly: `Ptr Block Int Float Scalar Record Map File Unknown Bytes Ints Floats`, the types the program (or a lexicon it uses) declares, and `Word(..--..)` for word parameters. A tag the checker does not recognise (`n:Sclaar`, `p:ptr`) is a `TypeError`.
- In a positional signature a bare tag declares a type. An untagged token that is not a tag is a parameter name and declares nothing: `#f ( ptr -- n:Int )` constrains its input no more than `#f ( thing -- n:Int )`. Write the tag if you want the check.
- Types are checked at every call: an argument of the wrong type is a `TypeError`.
- The body must change the stack by outputs minus inputs (`ArityMismatch` otherwise) and leave the declared types (`TypeError`); only a result the checker sees as Unknown is taken on trust (section 5, typed wrappers).

### The implicit entry frame

When every input has a name and the body uses an input name where no frame binds it, the word binds all its inputs, in order, as if the body began with `-> [ names ]`. This does not happen when the body begins with a frame. A body that binds the names itself before using them (`swap -> [ b a ] a b -`) is unchanged, and a body that never mentions them works on the stack.

```scrooge
#sq ( x:Int -- y:Int ) x x * end
#dist2 ( x:Int y:Int -- d:Int ) x sq y sq + end
3 4 dist2 print_int
```

An input name that is also a word (the program's, a library word or a primitive) would be a call to that word, so the word is rejected: `ParamNamedLikeWord` (for a primitive's name, `ReservedWordIdentifierError`). Rename the input.

Rejected: the input `sq` is called, not read (`ParamNamedLikeWord`).

```scrooge-rejected
#sq ( x:Int -- y:Int ) x x * end
#area ( sq:Int -- a:Int ) sq sq * end
3 area print_int
```

An input that the entry frame binds and the body never reads draws `WARNING UnusedInput`.

### Explicit entry frames

A frame `-> [ ... ]` at the start of a body is the entry frame and must bind exactly as many names as the signature has inputs (`ArityMismatch` otherwise). Write one only to rename the inputs (`-> [ lo hi ]`) or to bind an unused input to `_` (`-> [ id _ ]`). One that names every input by its own name, in order, while the body uses them repeats the implicit frame and is a `ParseError`: delete it.

```scrooge
#span ( a:Int b:Int -- c:Int ) -> [ lo hi ] hi lo - end
#first ( id:Int extra:Int -- r:Int ) -> [ id _ ] id 1 + end
1 5 span 7 9 first + print_int
```

### Frames

`-> [ a b ] rest` pops one value per name and binds them in stack order: the first name gets the deepest value, the last name the top one (`1 2 -> [ x y ]` binds x=1, y=2), the order of a signature's inputs. Each mention of a name pushes its value again. A frame variable has the type the signature declared for it.

- The list holds names only: a number, a string or `|` in it, a name glued to the `]` (`-> [ a b]`), an empty list `-> [ ]`, and `->` with no `[ names ]` are `ParseError`s.
- A frame binds at most 64 names; for more state use a `#record` (section 5).
- `_` may be listed any number of times and drops its value; reading `_` is a `ParseError`.
- A frame takes its values from what the body has pushed and from the word's inputs, never from below them: `n drop -> [ x ]` is an `ArityMismatch`.
- A frame name cannot be updated. To change a value, bind a new name.
- The `[ ... ]` after `->` holds names; the body is not bracketed. A `[ ... ]` after the names is a value: `-> [ x ] [ 1 2 3 ]` binds x and then pushes the Block `[ 1 2 3 ]`.
- A frame name the code after it never reads draws `WARNING UnusedName`: use it, or bind it to `_`.

### Scope

A frame's scope runs to the end of the enclosing block: in `-> [ x ] A B` both A and B, and any later frame, see `x`; consecutive sibling frames inherit names they do not shadow, and a trailing `if` sees the active names. An if branch ends at its `]`, and nothing after it can reach inside. A loop or map/fold body is the same for each iteration.

A name has one meaning in a body, so these are errors:

- `AliasRebindsOuter`: a frame inside a loop or map/fold body, or inside a if, and_then or or_else branch, that binds a name bound before it. In a loop the value would be new for one iteration and the outer one would never change: carry the value as loop state (section 3). In a branch, let both branches leave the value and bind it after the if: `x 3 > if [ 1 ] else [ m ] -> [ m2 ]`. `_` is exempt.
- `AliasShadowsWord`: a frame name spelled like one of the program's own words that its file can call (its own, or one of a module it uses).
- `ParamNamedLikeWord`: an input named like a word the body calls.

These hold in the program's own files; a library word's input and frame names are its own.

Rejected: `total` is rebound inside the loop (`AliasRebindsOuter`).

```scrooge-rejected
#count_up ( n:Int -- total:Int )
  0 -> [ total ]
  n [times| i | total i + -> [ total ] ]
  total
end
5 count_up print_int
```

### Argument labels

`x :name` after a value names the parameter it is for: `p :ptr 0 :index 5 :value hwrite`. A label is checked against the parameter names of the call that takes the value (a primitive's names are those `--lookup` prints) and never reorders anything. A label that names another parameter, or none, is an `ArgumentLabel` error. Labels cost nothing at run time. A label does not name the value: after `d Dec_hf :h`, `h` is not a name (`UnknownWordError`); bind it with `-> [ h ]` to use it again.

An argument is checked when any of these holds:

- it is labelled;
- it is passed by a frame name, an input name or a word's declared result name equal to the parameter's name;
- its parameter has a type that no other parameter of the call has and that is not Scalar or Unknown (a Ptr among Ints, a Float among Ints, a Bytes, a Dict), so swapping it would be a TypeError.

Labels are optional (since v2.37; before, a call with 4 or more inputs needed them). With `--labels-required N`, a call with N or more inputs must have every argument checked, or it is an `ArgumentLabel` error; not a word's call to itself (a loop step, which passes its state in its own order). So, with that option, is an unlabelled value of the same distinct type as the container it goes into (a Vec pushed into a Vec: write `vs v :value vec_push`).

```scrooge
#clear_row ( cells:Ptr start:Int width:Int -- )
  cells start :start width :count 0 :value hfill
end
3 hnew -> [ p ]
p :ptr 0 :index 5 :value hwrite
p 1 2 clear_row
p 0 hread print_int
```

Rejected: `:count` labels the value in the start's place, and `:start` the one in the count's; a label never moves a value (`ArgumentLabel`).

```scrooge-rejected
#clear_row ( cells:Ptr start:Int width:Int -- )
  cells start :count width :start 0 :value hfill
end
3 hnew 0 2 clear_row
```

`WARNING ArgumentOrder` marks a name passed in the position of another parameter of that name: two names swapped (`b a sub` where `sub` takes ( a b )), or one name in another's place (`data path f_write_file`, which takes ( path str )). It is not given for the operators (`+ - * / mod = < min bitand` ...), whose inputs ( left right ) name positions, nor, for one name in another's place, for a word's call to itself (`b a b mod gcd`). Give your words parameter names that say what each input holds, as the primitives and library do (`vec_set ( vec index value )`); label an argument (`path :str`) when the order is meant.

### Word parameters

A word may take other words as its last inputs, each declared `Word(types--types)` with the types separated by commas and no spaces: `step:Word(Ptr,Int--)`. The inputs are bound by the implicit entry frame. In the body `step` calls the word passed, and `'step` passes it on to another word that takes a word parameter. A call passes word references written directly before it: `p 3 'add_step each_cell` (a primitive too: `'min`).

- The effect of the word passed must match the declaration (`TypeError`), for a library word too.
- A one-letter lowercase type is a type variable: it takes the type the passed word has there, and the call checks its value against it. With `vec_sort_by_ctx ( vec:Vec ctx:c less:Word(c,Unknown,Unknown--Bool) -- )` and `#before ( graph:G left:Int right:Int -- f:Bool )`, `rows g 'before vec_sort_by_ctx` needs g to be a G.
- A reference anywhere else, or a call without its references, is a `ParseError`.
- Each distinct set of words passed compiles as an ordinary word, named like `each_cell<add_step>` in messages. There are no function values at run time: a word cannot be stored in a variable, a Block or the heap.
- A word with word parameters that is never called is checked only for its names (an unknown word is an `UnknownWordError`) and draws `WARNING UnusedWordTemplate` (except in a program whose module's own test calls it).
- A `less` word for a sort gives a Bool, true when its first value comes first: `sort_cmp 0 <`, not `sort_cmp`, whose -1/0/1 is an Int and so a `TypeError` against `Word(..--Bool)`.

```scrooge
#each_cell ( cells:Ptr count:Int step:Word(Ptr,Int--) -- )
  count [times| i | cells i step ]
end
#add_step ( cells:Ptr index:Int -- )
  cells index cells index hread index + hwrite
end
3 hnew -> [ p ]
p 3 'add_step each_cell
p 2 hread print_int
```

### Private words, tests

- In a module, a word whose name is `_` followed by a letter or digit (`#_step`) is visible only in that module's file; calling another module's one is an `UnknownWordError` that says it is private. In the program's own file `_` names are ordinary.
- A word `#test_name ( -- ok:Bool )` is a test. `scroogec_fast --test FILE` runs every test word FILE defines, prints `PASS` or `FAIL` for each, and exits 1 if any failed. No word may call a test (`TestWordCalled`); top-level code may. A word named `test_...` with another shape is a `ParseError`. A program's check and build leave out the tests of the modules it uses; check those with `--check-only MODULE`, `--test MODULE` or `--test --deep MAIN`.
- In tests, use the util lexicon's `expect ( ok msg -- ok )`, `expect_eq ( got want msg -- ok )` and `expect_near ( got want tol msg -- ok )`, which return their Bool and print what failed. Combine several checks with `and`, one `and` per check after the first, so the test leaves one Bool. A test whose code must stop the program begins with `"msg" expect_stop` (and only there; comments before it are fine); the run's time limit and the rest are in section R 2.

```scrooge
use "util"
#sq ( x:Int -- y:Int ) x x * end
#test_sq ( -- ok:Bool )
  3 sq 9 "3 squared" expect_eq
  0 sq 0 = "0 squared" expect and
end
```

### Small words

Build programs from words that each do one job. A word that does one job may be of any size; where it does two, make each a word named after what it does. `WARNING LargeWord` (a hint, not a limit, since v2.37) marks a word over 60 tokens or with more than 3 nested conds and loops; a data literal or a string counts as one token, an argument label (`:name`) as none, a if ladder (`a if [ .. ] else [ b if [ .. ] else [ .. ] ]`) as one level, and a `#test_` word has only the nesting limit. A small word that does not recurse is compiled in place and costs no call.

## 3. Control flow and loops

### if

`flag if [ true-body ] else [ false-body ]` is the only branch (since v2.34; `cond`, `when` and `unless` are unknown words whose message names `if`, except under `--legacy-order`). The flag is an unbracketed expression and a Bool. A flag of another type (an Int, an enum value, a Block, a Float) is a `TypeError` here and for `and_then` and `or_else`: compare a number (`n 0 !=`), compare an enum with a member (`cmd Cmd_open =`), test a Block's length (`b block_len 0 >`).

- Both branches must have the same net stack effect, count and types (`ArityMismatch` otherwise). A branch whose terminal call is `abort`, `exit`, or a word of the program whose body always ends in one of them (a "die" word) is exempt: the other branch's effect is used.
- The else-branch may be omitted: `flag if [ body ]` is `flag if [ body ] else [ ]`, so the body must leave the stack as it found it. An if with both branches empty is a `ParseError`; one empty branch is allowed.
- The if ends with its last `]`. An `else` anywhere else is a `ParseError`. `end` closes only a definition: an `end` written to close an if ends the word there, and the error names the `]` it should have been.
- A choice among several cases is a ladder: `a if [ .. ] else [ b if [ .. ] else [ .. ] ]`.

```scrooge
#sign ( n:Int -- s:Int )
  n 0 < if [ -1 ] else [ n 0 > if [ 1 ] else [ 0 ] ]
end
#safe_div ( a:Int b:Int -- r:Int )
  b 0 = if [ "divide by zero" abort ] else [ a b / ]
end
-5 sign 7 2 safe_div + print_int
```

Rejected: an if flag that is a Block (`TypeError`).

```scrooge-rejected
#nonempty ( b:Block -- f:Bool )
  b if [ true ] else [ false ]
end
```

### if without else

`a if [ body ]` runs the body when a is true, `a not if [ body ]` when a is false. The body's net effect must be 0 and nothing is left. An empty body is a `ParseError` (there is no early return, so the lines after it always run).

```scrooge
#report ( n:Int -- )
  n 0 < if [ "negative" abort ]
  n print_int
end
3 report
```

### and_then, or_else, select

`a and_then [ b ]` is the value of b when a is true, else false; `a or_else [ b ]` is true when a is, else the value of b. a is a Bool, and b runs only when needed and must leave exactly one Bool. `and` and `or` evaluate both sides, so guard an access with `and_then` (`WARNING EagerGuard` marks `and`/`or` whose right side reads an element after a check). `vt vf flag select` is vt when flag is true, else vf; both operands are always evaluated.

```scrooge
#starts_with ( b:Block x:Int -- f:Bool )
  b block_len 0 > and_then [ b 0 block_get x = ]
end
nil 7 starts_with bool_to_int 10 20 true select + print_int
```

### Counted loops

```text
n [times| i | body ]           body runs n times, i = 0, 1, ..., n-1
lo hi [for| i | body ]         i = lo, lo+1, ..., hi-1 (half-open)
a0 b0 n [times| i a b | body ] the loop carries a and b
```

- n, lo and hi are Ints (a Float or Scalar is a `TypeError`; a value of unknown kind that is not an integer stops the program). Zero iterations when n <= 0 or hi <= lo.
- Two literal bounds with lo >= hi (`16 1 [for|`) are a `ParseError`; count down with `15 [times| k | 15 k - -> [ i ] ... ]`. A literal count of 0 or less right before `[times|` is a `ParseError` too. A literal upper bound of 1 or less after a computed lower bound (`n 1 [for|`) draws `WARNING ForBounds`.
- Carried state is named after the index. The names are bound, deepest first, from the values just below the bound(s), and the body must leave exactly their next values, deepest first. A carried name is fresh: it may not repeat a name bound outside the loop. `scroogec_fast --name-carries FILE` rewrites older code that pushed the values again at the start of the body (`[times| i |`) into this named form.
- A loop without carried names leaves the stack as it found it; a body that takes a value from below the loop without naming it is an `ArityMismatch`.
- The body sees the index (an Int) and every name in scope. Loops nest, and an inner body sees the outer index and carried names. There is no `break`: stop early with `until`/`while`, or write a self-recursive word.

```scrooge
#sum_to ( n:Int -- total:Int ) 0 n [times| i sum | sum i + ] end
#fact ( n:Int -- r:Int ) 1 1 n 1 + [for| i prod | prod i * ] end
#fib ( n:Int -- r:Int ) 0 1 n [times| i a b | b a b + ] drop end
10 sum_to 10 fact + 20 fib + print_int
```

### until, while

`until [ c ]` or `while [ c ]` as the first thing in a times/for body. c runs before each trip, the first included; `until` ends the loop when c is true, `while` when c is false. c leaves exactly one flag, takes nothing off the stack, and sees the index, the carried names and every name in scope. The loop then leaves what it carries. Anywhere else `until` and `while` are a `ParseError`.

```scrooge
#first_over ( limit:Int -- total:Int )
  0 100 [times| i sum | until [ sum limit > ] sum i + ]
end
20 first_over print_int
```

### find

`n [find| i | c ]` leaves the first i in 0..n-1 for which c is true, or -1, and stops there (`10 [find| i | i i * 30 > ]` is 6). Over a Block's elements, `blk [find| i v | c ]` names element i as v (since v2.35): `[ 3 -1 4 ] [find| i v | v 0 < ]` is 1; a Vec or a compact array gives its length and reads the element (`v vec_len [find| i | v i vec_get k = ]`). c leaves one Bool and takes nothing from below it. Test "none matched" with `0 <` and "one matched" with `0 >=`; comparing the result directly with 0 by `=`, `!=`, `>` or `<=` is a `FindCompare` error (bind the index first to ask about index 0).

```scrooge
#has_space ( text:Block -- f:Bool )
  text [find| i c | c ' ' = ] 0 >=
end
"a b" has_space bool_to_int print_int
```

### Recursion

Other loops are words that call themselves. A call in terminal position (the word's last call, or the last call of a if branch that ends the word) is a jump that keeps no memory per trip. Words that call each other in terminal position form a loop too when every word of the cycle takes its state as inputs; a cycle through a word without inputs nests one call per trip and draws `WARNING MutualRecursion`. Any other call nests one level, and the program stops at 65,536 nested calls with `Fatal: Max frames exceeded`: keep a recursion as deep as the input on a Vec instead.

```scrooge
#fact_iter ( n:Int acc:Int -- r:Int )
  n 0 = if [ acc ] else [ n 1 - n acc * fact_iter ]
end
5 1 fact_iter print_int
```

### map and fold

```text
block [map| idx val ctx | body ]              body ( idx val -- val' )
start block [fold| idx acc val ctx | body ]   body ( idx acc val -- acc' )
```

The value walked is a Block; anything else known (an Int, a Bytes) is a `TypeError` (to repeat n times use `[times|`). The fold's start value is pushed before the block and its result has its type. Write `_` for an unused ctx: a ctx name the body never uses is a `ParseError`. A used ctx is pushed between the start and the block (`0 ctx block [fold| ...`), or before the block for a map (`ctx block [map| ...`).

```scrooge
#sum ( block:Block -- total:Int ) 0 block [fold| idx acc val _ | acc val + ] end
#double_all ( block:Block -- doubled:Block ) block [map| idx val _ | val 2 * ] end
#add_all ( block:Block step:Int -- r:Block ) step block [map| idx val by | val by + ] end
[ 1 2 3 ] double_all 10 add_all sum print_int
```

## 4. Blocks

A Block is an ordered set of typed slots: an array when all slots have one type, a record when they differ. Its shape (slot count) and slot types never change; a slot's value may be replaced by one of the same type.

```text
b i block_get     ( block:Block index:Int -- value )
b i v block_set   ( block:Block index:Int value -- result:Block )
```

- `block_set` is a functional update: it copies the Block, writes one slot and returns the new Block; the original is unchanged. Giving a slot a value of another type is rejected wherever both types are known (unchecked when either is Unknown).
- Building a Block: `nil ( -- [] )`, `pair ( first second -- [first second] )`, and `cons ( block value -- result )`, which puts the value **in front**: `[ 1 2 ] 3 cons` is `[ 3 1 2 ]`. So a Block built by consing in a loop or a fold holds the values in the reverse of the order they came: `nil [ 1 2 3 ] [fold| i acc v _ | acc v cons ]` is `[ 3 2 1 ]`. Call `reverse` (util) on the result when the order matters, or collect into a `vec` (`vec_push` keeps the order).
- `block_get`/`block_set` work only on a Block: on a Ptr, a number or a File they are a `TypeError`.
- The old spellings (`at`, `array_at`, `arr_at`, `list_at`, `block_at`, `array_get`, `list_get`, `record_get`, `array_set`, `list_set`, `record_set`) are a `ParseError` when called. They may name an input, a frame value or a loop's index or carried value, but not a word (`DuplicateWordError`).
- The library's collections use the same shape: `vec_get`/`vec_set`, `dict_get`/`dict_set`, `floats_get`/`floats_set`, a record's `Name_field`/`Name_field_set`.

```scrooge
[ 1 2 3 ] -> [ b ]
b 0 9 block_set -> [ c ]
b 0 block_get c 0 block_get + print_int
```

## 5. Heap, records, structs, types, enums, regions

### Heap cells

`size hnew` allocates cells; each starts as the integer 0 and holds one value of any kind. `ptr idx hread` reads one, `ptr idx val hwrite` writes one in place.

- A Ptr is opaque: `ptr 1 +` is a `TypeError`. Compute the offset as an Int and pass it: `ptr offset hread`.
- `block_get` indexes a Block value and `hread` a heap Ptr; they are not interchangeable.
- Every word that stores into, adds to or writes to something takes that thing first, then any index or range, and the value last: `p i v hwrite`, `p start count v hfill`, `b x cons`, `v x vec_push`, `d k v dict_set`. A range is a start and a count everywhere.
- To swap two cells, read both before writing either.
- A cell owns what it holds (overwriting it or releasing it releases the value), and a Block owns the Blocks inside it.
- Bulk words: `hmove ( src soff dst doff count -- )` copies cells, overlap-safe; `hfill ( ptr start count value -- )` fills a range; `hresize ( ptr count -- )` resizes an allocation in place, so every Ptr to it stays valid (new cells are 0). A range outside the allocation is a fatal error.
- `hnull` is a Ptr to nothing, for an absent link: test with `p hnull =`; reading or writing through it is fatal.

### Typed wrappers

`hread` gives an Unknown. Confine raw heap access to a few named words whose signature states the real type; the checker trusts it at the call site. Only an Unknown may be asserted this way: a result whose type the body is known to leave is checked against the signature (`#wrap ( -- raw:Bytes ) 5 end` is a `TypeError`). The one other form is a File constant: a word whose body is one integer (`#f_stdout ( -- fh:File ) 1 end`).

```scrooge
#row_at ( tbl:Ptr idx:Int -- row:Block )
  tbl idx hread
end
```

### Regions and marks

`hmark ( -- mark )` and `hrelease ( mark -- )` bound heap growth: `hrelease` frees every cell allocated since the matching `hmark`. Using a Ptr obtained in between after the release is a fatal error that names where it was allocated and which `hrelease` freed it. Memory never released stays allocated.

`region [ body ]` is `hmark`, the body and the matching `hrelease` as one statement.

- The body may leave numbers and Blocks (a Block outlives the release), and takes nothing from below it.
- A heap value it leaves (a Ptr, record, Bytes, Ints, Floats, Vec, Dict) is a `RegionEscape`.
- Storing a value allocated in the region into a container that existed before it (`hwrite` or `hfill` into an outer Ptr, an outer record's setter, `vec_push`/`vec_set`/`dict_set` on an outer collection, the list, map, array and record lexicons' setters) is a `RegionEscape`. A value counts as allocated in the region when it comes from an allocating word (`hnew`, `bytes_new`, `ints_new`, `floats_new`, a record's `_new`, `vec_new`, `dict_new`, ...) or from a program word that returns one. Escapes the checker cannot see are caught at run time.
- An outer Vec, Dict, list or StrBuf may still grow inside the region, so a region around one record's work can push a number, a string or a struct onto an outer Vec.

`WARNING AllocInLoop` marks a word called on every trip of a loop (times, for, find, map, fold, or self-recursion) that allocates memory nothing frees; allocate once before the loop or put `region [ ]` around one trip's work. A word every call of which runs inside a region draws none.

```scrooge
#work ( n:Int -- total:Int )
  n hnew -> [ scratch ]
  scratch 0 :start n :count 1 :value hfill
  0 n [times| i sum | sum scratch i hread + ]
end
region [ 10 work ] print_int
```

Rejected: a Ptr allocated in the region is stored into an older one (`RegionEscape`).

```scrooge-rejected
4 hnew -> [ p ]
region [ 8 hnew -> [ b ] p 0 b hwrite ]
```

### Records

`#record Name ... end` names a heap layout and generates typed words for it. Each field is `name Type count init`:

- Type: a type tag, a declared type or a record.
- count: a positive number of cells (1 for one value; a whole Bytes, Ints or Floats array is one value).
- init: one token every cell starts with: a number, a string, `nil` (only for a Block field), `hnull`, an enum member, or a word that takes nothing and leaves one value (make a compact array, Vec or Dict field so: `#mk_w ( -- a:Floats ) 0 floats_new end`, then `w Floats 1 mk_w`). It is required and checked against the type.

For `#record State grid Int 81 0 ... end` the generated words are:

- `State_new ( -- record:State )`, `State_size ( -- cells:Int )`, `State_raw` (its Ptr) and `State_of ( base:Ptr -- value:State )`;
- per field, record first and value last: `State_grid ( record index -- grid )`, `State_grid_set ( record index grid -- )`, and for a number field an adder, `State_grid_add ( record index amount -- )`; a count-1 field has no index (`State_kids ( record -- kids )`, and its adder `Pt_x_add ( record:Pt amount:Float -- )`, so `p 1.0 Pt_x_add` is `p p Pt_x 1.0 + Pt_x_set`); a field named record or index makes the parameter self or idx;
- `State_grid_off ( -- offset )`, the field's first cell, for words that take a Ptr and a raw offset.

A record is its own type (a Ptr at run time): passing it where a Ptr or another record is expected is a `TypeError`. A field of a record type holds that record or `hnull`. Fields are laid out in order and cannot overlap; an index is checked only against the whole allocation. A field may not be named `size`, `new`, `of`, `raw` or `end` (`ParseError`). `#record (` starts an ordinary word named record.

```scrooge
#record State
  grid Int 81 0
  rowm Int 9 -1
  kids Block 1 nil
  next State 1 hnull
end
#mark_cell ( s:State cell:Int -- )
  s cell 1 State_grid_add
  s 0 cell State_rowm_set
end
State_new -> [ s ]
s 4 mark_cell
s 4 State_grid s 0 State_rowm + print_int
s State_raw :ptr State_rowm_off :start 9 :count 0 :value hfill
s State_next hnull = bool_to_int print_int
```

### Distinct types and enums

`#type Name Base end` declares a type that is a Base (Int, Float, Ptr, Block or File) at run time and its own type to the checker. `#enum Name member ... end` declares one whose values are the codes 0, 1, ... in order. Both cost nothing at run time, and a type name starts with a capital letter.

- `#type` generates `Name_of ( base -- value )` and `Name_raw ( value -- base )`. `#enum` generates those (Base Int, and `Name_of` aborts on a number that is not a code), one word per member (`Kw_select`), `Name_count` and `Name_name ( value -- name:Block )`.
- `=`, `!=`, `<`, `>`, `min` and `max` take two values of the same distinct type. A distinct value against another known type is a `TypeError`.
- Any other use needs the base: `k 1 +`, `k print_int` and a Kw passed for an Int are `TypeError`s (write `k Kw_raw`); an Int passed for a Kw is one too (write a member or `n Kw_of`).
- A word declared to return a distinct type must leave one, and a word declared to return another type must not leave one (`#d ( -- k:Kw ) 118 end` is a `TypeError`).
- `hread`, `block_get` and the like give Unknown, accepted anywhere: keep distinct values in record fields of that type to keep the check.
- A program cannot declare a type of the same name as one a lexicon it uses declares. `#type (` and `#enum (` start ordinary words.

```scrooge
#enum Kw select from where union end
#record Tk kind Kw 1 Kw_select val Int 1 0 end
#is_union ( t:Tk -- f:Bool ) t Tk_kind Kw_union = end
Tk_new -> [ t ]
t Kw_union Tk_kind_set
t is_union bool_to_int print_int
Kw_count print_int
```

Rejected: an Int compared with a Kw (`TypeError`).

```scrooge-rejected
#enum Kw select from where union end
#record Tk kind Kw 1 Kw_select val Int 1 0 end
#bad ( t:Tk -- f:Bool ) t Tk_val Kw_union = end
```

### Structs

`#struct Name field Type ... end` declares an immutable value of its own type, a Block of its fields at run time. It generates `Name_make ( f1 ... fn -- value )` with the field names as inputs (so a call can be labelled), a getter `Name_f ( value -- f )` per field, an update `Name_with_f ( value f -- value )` that returns a new value and leaves the old one as it was (`self` when a field is named value), and `Name_of`/`Name_raw`. Two values of one struct type compare with `=` and sort field by field in declaration order, and `to_str` writes them whole. A field type is any type tag, including another struct, an enum or a compact array. A field name must not make a generated name twice (`x` beside `with_x`). `#struct (` starts an ordinary word.

```scrooge
#struct Pt x Int y Int end
1 :x 2 :y Pt_make -> [ p ]
p 5 Pt_with_x -> [ q ]
p Pt_x q Pt_x + print_int
```

## 6. Bracketed values are data

A `[ ... ]` written as a value (anything but an if branch, an if or region body, a loop or a map/fold) is a data literal. It may hold only literals (numbers, strings, `nil`) and other such `[ ... ]`, nested to any depth: `[ 1 [ 2 3 ] "ab" nil ]`. Anything else inside (a word, a name, a binding, an if) is a `ParseError`. Build a Block from computed values with `cons` or `pair`, or `block_set` on a literal of the right shape. Cond branches and loop and map/fold bodies are code and nest freely.

```scrooge
#make_pair ( x:Int y:Int -- p:Block ) x y pair end
[ 1 [ 2 3 ] "ab" nil ] block_len 3 4 make_pair 1 block_get + print_int
```

Rejected: a name inside a data literal (`ParseError`).

```scrooge-rejected
#make_pair ( x:Int y:Int -- p:Block ) [ x y ] end
```

## 7. Primitives

The ones a program uses most, by group. `--lookup NAME` gives any word's signature and parameter names; section R 7 has the rest.

**Stack.** `dup ( v -- v v )`, `drop ( v -- )`, `swap ( a b -- b a )`, `rot ( a b c -- b c a )`, `over ( a b -- a b a )`. Their results are Unknown: prefer frame names.

**Arithmetic.** `+ - * /` and `mod` (remainder) ( left right -- result ). With two Ints, `/` rounds down and `mod` is the matching remainder, with the divisor's sign: `-7 2 /` is -4, `-7 2 mod` is 1, `7 -2 mod` is -1 (C truncates instead). With Floats `/` divides as floats; `mod` needs Ints. Division or remainder by 0 is fatal; Int `+ - *` wrap on overflow. `min max ( left right -- result )` and `abs ( number -- result )` keep the kind.

**Compare and logic.** `= != < > <= >=` give a Bool; two numbers compared are of one kind. `=` and `!=` also compare Blocks element by element (so strings), Ptrs by identity, and values of different kinds as unequal, but between a Block or Bytes and a value of another known kind they are a `TypeError`. `<` and `>` take numbers only; order Blocks and strings with `sort_cmp ( left right -- order )`, -1, 0 or 1 (numbers before Blocks, Blocks element by element, a prefix first). `and or ( left right -- flag )` are eager; `not ( flag -- result )`.

**Bits** (Ints). `bitand bitor bitxor ( left right -- result )`, `bitnot ( value -- result )`, `bitshl bitshr ( value shift -- result )`, value first (`1 k bitshl` is 2^k); `bitshr` is logical; a count of 64 or more gives 0, a negative count is fatal, and a literal count outside 0..63 before the shift is a `TypeError`. `bitcount bitctz bitclz ( value -- count )`; `bitctz`, `bitclz` of 0 are 64.

**Conversion and math.** `to_float ( number:Scalar -- result:Float )`; `to_int` truncates toward zero and `floor` rounds down (`-2.5 floor` is -3), both ( number:Scalar -- result:Int ) and fatal on NaN, infinity or a float outside 64 bits. `exp log sqrt ( number:Scalar -- result:Float )`, `pow ( base exponent -- result:Float )`; trigonometry is the `math` lexicon. `rand ( -- number:Float )` is uniform on [0, 1); `seed ( value:Int -- )` restarts it, and an unseeded run is `0 seed`'s.

**Blocks.** `nil ( -- [] )`, `cons ( block value -- result )` (value in front), `pair ( first second -- block )`, `block_len ( block:Block -- length )` (on a Bytes, Ints, Floats or Vec, a `TypeError`), `block_slice ( block start count -- slice )` (clamped; a count <= 0 gives an empty Block), `block_get`, `block_set`.

**Heap.** `hnew hread hwrite hmove hfill hresize hnull hmark hrelease` (section 5); `hsort ( ptr start count -- )` sorts cells stably in `sort_cmp`'s order (a cell holding a Ptr is fatal).

**Compact arrays.** Bytes, Ints and Floats hold raw elements and are types of their own; the array comes first. `bytes_new ints_new floats_new ( count -- array )` (zeros), and for each prefix `_len ( array -- length )`, `_get ( array index -- value )`, `_set ( array index value -- )` (a Floats takes a Scalar), `_fill ( array start count value -- )`, `_move ( src soff dst doff count -- )`, `_resize ( array count -- )`. An index or range outside the array, a byte outside 0..255 or a float stored in an Ints stops the program; `hread`/`hwrite` on one stop too, and are `TypeError`s when its type is known. Also: `bytes_to_block`, `bytes_from_block`, `ints_sort`, `floats_sort`, `bytes_read`, `bytes_write`, C kernels for inner loops (`floats_dot`, `floats_axpy`, `floats_sum`, `floats_argmax`, `ints_sum`, ...), and `bytes_be32`-style header reads.

**Output.** `print_char ( ch -- )`, `print_int ( value:Int -- )` (a Float is a `TypeError`), `print_float ( number:Scalar decimals:Int -- )` (0 to 17 decimals), `to_str ( value -- str:Block )` (any value as text), `trace ( value -- )` (to stderr, with its line). `str_print` is in the `strings` lexicon.

**Ending.** `abort ( msg:Block -- )` prints `ABORT: ` and msg to stderr and exits with status 1; `exit ( code:Int -- )` exits with code (0 to 255), flushing stdout. Neither returns. A fatal error prints `Fatal: ...` and the running words, innermost first, and exits with status 70.

**In Part II (section R7).** Files (`fopen fclose fgetc fputc fread fwrite freadline freadline_into fread_into fwrite_from fflush fseek ftell`; section 12), `argc argv getenv` (13), `clock_ns`, `call_place`, `type_of`, `float_to_str`, `str_to_float`, `block_fnv`, `dict_probe`, `block_digits`, `block_rfind` (7).

## 8. Lexicons and modules

- `use "name"` at the top of a file loads a library lexicon (`util`, `strings`, `vec`, `dict`, `file`, `args`, `math`, ...); names resolve only for lexicons the file uses. Calling a lexicon word without its `use` is an `UnknownWordError` that names the `use` line to add.
- `use "name"` loads `name.sg` from the directory of the file that says it (or a path: `use "../src/graph"`) when that file exists, and otherwise the lexicon called `name`. A `use` that names neither is a `ParseError`. A module named like a lexicon takes the lexicon's place in the whole program, with `WARNING ModuleShadowsLexicon` (since v2.28; it used to be refused): the program then sees none of that lexicon's words, so a module meant to sit beside the lexicon needs another name.
- A module holds word definitions and `use` lines, and no top-level code (`ParseError`). A file calls its own words and those of the files in its own `use` lines only. Two modules may use each other; a file may not use itself or the program's own file.
- Before writing a helper, check `library/manifest.sm` or `--apropos`: the word may exist.

```scrooge
use "vec"
use "strings"
4 vec_new -> [ v ]
v 3 vec_push
v 5 vec_push
v vec_len int_to_str str_print
```

## 9. Errors and warnings

A REJECT lists every error, in source order, and exits with status 1 (ACCEPT: 0); it also removes any earlier binary at the output path. Words with a stack-effect error are not type-checked; every other word is. Top-level code is checked from an empty stack.

| Error | Given for |
|---|---|
| `ArityMismatch` | a body's net effect against its signature, an entry frame's count against the inputs, unequal if branches, a frame or loop body taking values from below its reach |
| `TypeError` | a wrong argument type at a call; Int with Float, or Scalar where Int or Float is taken; a distinct type used as another; `block_get` into a Ptr, number or File; an unknown tag |
| `ArgumentLabel` | a label naming another parameter; with `--labels-required N`, an unchecked argument of a call of N or more inputs, or an unlabelled value of its container's distinct type (section 2) |
| `UnknownWordError` | a call to a word that does not exist here (or is private to another module) |
| `ParseError` | unbalanced brackets, a signature without parentheses, code in a data literal, `->` without `[ names ]`, a malformed `if`, a stray `else`, an `end` outside a definition or inside an open `[`, a definition with no `end`, and the other forms named in sections 2 to 6 |
| `ReservedWordIdentifierError` | a reserved word (section 10) as a frame name, a result name, an input the body mentions, or a definition's name |
| `DuplicateWordError` | a definition with the name of a primitive or of another program word (one named like a used lexicon's word shadows it, with `WARNING ShadowsLibrary`, since v2.26) |
| `AliasRebindsOuter`, `AliasShadowsWord`, `ParamNamedLikeWord` | section 2, scope |
| `FindCompare`, `RegionEscape`, `TestWordCalled` | sections 3, 5, 2 |
| `NothingRuns` | a build of a file with words and no top-level code (`--check-only` accepts it, and warns when `#main` is never called) |

Warnings, on stderr after ACCEPT, never reject: `UnusedInput`, `UnusedName`, `ArgumentOrder`, `UnusedWordTemplate`, `ThreeWayLess`, `LargeWord` (section 2), `EagerGuard`, `ForBounds`, `MutualRecursion` (3), `AllocInLoop` (5), and:

- `NotATest`: a word named `_test_...` with a test's shape that nothing calls.
- `LikelySwapped`: a container parameter (Vec, Dict, Ints, Floats, Bytes) gets a value of unknown kind while a parameter that takes any value gets the container (`3 value_of keys vec_push`).
- `SimilarWords`: two or more words of 8 or more tokens that differ only in one or two called words (one word with a word parameter would do).
- `ShortName`: a word of three or more inputs with a one-letter input name.

## 10. Hard rules

- Reserved words, never a parameter name or frame alias: `use lexicon and or not if cond else map fold select nil end when unless and_then or_else until while region`, and every primitive whose name is a word (`dup`, `hnew`, `print_int`, `bytes_get`, `call_place`, ...) except `block_get` and `block_set`. The full list is in section R 10. Since v2.29 fourteen of them, names that read as nouns, may name an input, a result, a frame name or a loop's names: `min` `max` `pair` `over` `exp` `log` `seed` `exit` `trace` `pow` `abs` `sqrt` `floor` `rand`. In that scope the name is the value, so the primitive cannot be called there (`#clamp ( value:Int min:Int max:Int -- v:Int )` reads its bounds; a body that meant the primitive `min` gets an ArityMismatch that says so). No word may be named like any of them.
- Never shadow your own words or imported lexicon words with a definition or a frame name.
- An `if` condition is never in brackets.
- `if` branches match in count and type, except a branch whose terminal call is `abort`, `exit` or a word that always ends in one; an omitted else counts as `[ ]`.
- A `[ ... ]` value contains only literals and other such values.
- `block_get`/`block_set` only on a Block, never on a Ptr or a number.
- `block_set` never changes a Block's shape or a slot's type.
- No pointer arithmetic (`ptr 1 +`).
- `and`/`or` are eager: guard risky reads with `if` or `and_then`, not `and`/`or`.

# Part II: the reference

## R7. Primitives, every one

- Explicit Float Cast: `to_float` ( number:Scalar -- result:Float ).
- Absolute Value: `abs` ( number -- result ), of the same kind. Min/Max: `min`, `max` ( left right -- result ), two numbers of one kind, giving that kind.
- Real functions: `exp`, `log`, `sqrt` ( number:Scalar -- result:Float ) and `pow` ( base:Scalar exponent:Scalar -- result:Float ), base to the power exponent. They take Ints or Floats and always return a Float, with C's results at the edges: "0 log" is -inf, "-1 sqrt" and "-1 log" are nan, a large "exp" is inf (print_float prints these as inf, -inf, nan or -nan). `floor` ( number:Scalar -- result:Int ) is the largest integer not above number, as an integer ("-2.5 floor" is -3; an integer passes through; NaN, infinity or a float outside the 64-bit range is fatal, as for to_int). Sine, cosine, tangent, arctangent and pi are library words in the math lexicon (§8), so their names stay free in a program that does not load it.
- Random numbers: `rand` ( -- number:Float ) is a pseudo-random float, uniform on [0, 1), with 53 random bits (xorshift64*). `seed` ( value:Int -- ) restarts the sequence from the integer value; every seed, 0 included, gives a different sequence. A program that never calls seed gets the sequence of "0 seed", so a run is reproducible unless the program seeds from something that varies (for example clock_ns). An integer in 0..n-1: "rand n to_float * to_int".
- Stack Shufflers: `dup` ( value -- value value ) | `drop` ( value -- ) | `swap` ( first second -- second first ) | `rot` ( first second third -- second third first ) | `over` ( first second -- first second first ).
- Block Build: `cons` ( block value -- result ), value in front | `pair` ( first second -- [first second] ) | `nil` ( -- [] ) | `block_len` ( block:Block -- length ) (a Bytes, Ints, Floats or Vec is a TypeError naming its own length word; since v1.97). | `block_slice` ( block:Block start:Int count:Int -- slice:Block ), the count elements from index start as a new Block (a range is a start and a count everywhere, v1.83); the range clamps to the Block, and a count <= 0 gives an empty Block. O(count).
- Math: `+`, `-`, `*` | `/` | `mod` (remainder). The operand pushed first is the left one: "a b -" is a - b, "a b /" is a / b, "a b \" is a mod b, whatever computed a and b. In a long expression, check which value is below which: "w lr v * -" is w - lr*v, but "lr v * w -" is lr*v - w, and both are accepted. With two integers, `/` rounds DOWN (floor; since v1.83) and `mod` is the matching floored remainder, with the sign of the divisor ("-7 2 /" is -4 and "-7 2 \" is 1; "7 -2 /" is -4 and "7 -2 \" is -1), so a = b*(a/b) + a\b for every sign. C, and SQL engines such as SQLite, truncate instead (-7/2 is -3): write that as a word if you need it. With a float operand, `/` divides as floats; `mod` needs integers. Division or remainder by 0 is a fatal error. Integer `+`, `-`, `*` wrap around on overflow (two's complement, 64-bit). An operand that is not a number (a Block, a Ptr) is a fatal error at run time.
- Bitwise (integer operands only): `bitand`, `bitor`, `bitxor` ( left:Int right:Int -- result:Int ), `bitshl`, `bitshr` ( value:Int shift:Int -- result:Int ). "x n bitshl" and "x n bitshr" shift the 64-bit pattern of x by n bits, the value first and the count second: "1 k bitshl" is 2 to the power k, and "k 1 bitshl" is 2k; `bitshr` is LOGICAL (zero-filling: "-8 1 bitshr" is 9223372036854775804; use `/` for an arithmetic shift). A count of 64 or more gives 0; a negative count is a fatal error (it is always a bug, e.g. "1 d 1 - bitshl" with d=0). A literal count outside 0..63 written before the shift ("e 65536 bitshr") is a TypeError: the count is a number of bits, not a power (since v1.92) | `bitnot` ( value:Int -- result:Int ) | `bitcount`, `bitctz`, `bitclz` ( value:Int -- count:Int ): the number of set bits, trailing zero bits and leading zero bits of the 64-bit pattern (a negative number has bit 63 set); `bitctz` and `bitclz` of 0 are 64.
- Compare: `=`, `!=`, `>`, `<`, `>=`, `<=` (the last two primitives since v1.84), each giving a Bool. Two numbers compared are of one kind (`x 0.0 >` for a Float x); `=` and `!=` also compare Blocks and Ptrs. `<` and `>` compare numbers; an operand that is not a number is a fatal error at run time. To order Blocks, use `sort_cmp` ( left:Unknown right:Unknown -- order:Int ): -1, 0 or 1 in `hsort`'s order (element by element, a shorter Block first when it is a prefix of the other, numbers before Blocks), so two strings compare in byte order ("\"ab\" \"b\" sort_cmp" is -1). `=` and `!=` accept any two values: numbers compare by value (an integer equals a float of the same value), Blocks element by element (the same length and every pair of elements equal, recursively; a string is a Block, so this compares strings), Ptrs by identity (the same allocation), and values of different kinds are unequal. Since v2.14, `=` or `!=` between a Block or a Bytes and a value of another known kind (a Block and an Int, a Bytes and a Block) is a TypeError: the result would never change; compare two Blocks, or a byte of a Bytes with a number. `>` and `<` compare numbers.
- Logic: `and`, `or` ( left:Bool right:Bool -- flag:Bool ) (eager, both operands evaluated) | `not` ( flag:Bool -- result:Bool ) | `bool_to_int` ( flag:Bool -- number:Int ) (1 or 0). The Bools themselves are literals (section 1).
- I/O: `print_char` ( ch -- ) | `print_int` ( value:Int -- ) (a Float is a TypeError: convert it with to_int or floor, or use print_float) | `print_float` ( number:Scalar decimals:Int -- ), a number with 0 to 17 decimals, formatted as C's printf %.*f (so -0.5 with 0 decimals prints -0). Fixed-point and zero-padded integers: print_fixed and int_to_str_pad in the strings lexicon.
- Files: `fopen` ( path:Block mode:Int -- fh:File ok:Bool ) | `fclose` ( fh:File -- ok:Bool ) | `fgetc` ( fh:File -- ch:Int ok:Bool ) | `fputc` ( fh:File ch:Int -- ok:Bool ) | `fread` ( fh:File count:Int -- str:Block ) | `fwrite` ( fh:File str:Block -- written:Int ) | `freadline` ( fh:File -- line:Block got:Bool ) | `freadline_into` ( fh:File array:Bytes -- length:Int ), the next line into array from index 0 (newline consumed, not stored): its length, or -1 at the end of input; no Block per line, and a line longer than array is fatal (v1.84) | `fread_into` ( fh:File ptr:Ptr start:Int count:Int -- got:Int ) | `fwrite_from` ( fh:File ptr:Ptr start:Int count:Int -- written:Int ), the mirror of fread_into: the cells ptr[start..start+count) written as bytes in one call (each must hold an integer 0-255, else a fatal error) | `fflush` ( fh:File -- ok:Bool ), writes out what is buffered for fh now (stdout is block-buffered when it is redirected to a file, so a long run's progress lines appear only when the buffer fills or the program ends, unless flushed; stderr is unbuffered) | `fseek` ( fh:File pos:Int -- ok:Bool ) | `ftell` ( fh:File -- pos:Int ). See §12.
- Command line and environment: `argc` ( -- count:Int ) | `argv` ( index:Int -- arg:Block ok:Bool ) | `getenv` ( name:Block -- value:Block ok:Bool ), read-only. See §13.
- Call place: `call_place` ( -- place:Block ), where the running word was called from (`t.sg line 4 (in #test_up)`) in an -O0 build, and so under --test; an empty Block in an optimised build (since v2.20).
- Clock: `clock_ns` ( -- ns:Int ), nanoseconds from a monotonic clock. The epoch is arbitrary, so only the difference of two readings means anything: read it before and after the work and subtract.
- Heap Arena: `hmark` ( -- mark:Int ) | `hrelease` ( mark:Int -- ) | `hsort` ( ptr:Ptr start:Int count:Int -- ): sorts the cells start to start+count-1 ascending, in place, stably. Numbers are ordered as `<` orders them; a Block is ordered element by element (a shorter Block first when it is a prefix of the other), so strings sort in byte order and rows column by column; every number sorts before every Block. A cell holding a Ptr (at any depth), or a range outside the allocation, is a fatal error. The util lexicon's block_sort uses the same order. See §5.
- Runtime errors: a fatal error at run time (an out-of-range `hread`, "Modulo requires integers", "Max frames exceeded", ...) prints `Fatal: ...` and then the words that were running, innermost first, each as "in #word (defined line N)" ("strings.sg line N" for a library word), ending "in top level"; the program exits with status 70 (EX_SOFTWARE), so a fault is told apart from a program's own error stop (`abort`, or `exit` with 1: status 1). A word that calls no other word is not tracked, so a fault inside one is shown in its caller.
- Debugging: `trace` ( value:Unknown -- ) prints the line "trace line N: " and then the value to stderr (after flushing stdout), for a value of any type: a Block shows its first 64 elements, and as text when every element is a printable character; a Ptr shows its size. N is the line of the `trace` in the program's own file. For invariants, the util lexicon has an assert word, ( ok:Bool msg:Block -- ), which aborts with msg when ok is false (§8).
- Text of any value: `to_str` ( value:Unknown -- str:Block ) is the value written out as a string. Integers are written in decimal and floats so that they read back exactly and never look like integers (3.0). A Block is written as "[ 1 [ 2 3 ] ]", with every element. A Block of printable characters also carries its text as a comment, "[ 104 105 ] { \"hi\" }", so a string inside a row reads as one element. A Ptr is written as "Ptr#3(10 cells)". Use it for messages and tests: "x to_str str_print".
- Compact arrays: Bytes, Ints and Floats are heap arrays of raw elements (1, 8 and 8 bytes each, against 16 for a Ptr's value cells), types of their own to the checker and Ptrs at run time, released by `hrelease` like any allocation. The array comes first. `bytes_new` / `ints_new` / `floats_new` ( count:Int -- array ) make one, all zeros; `bytes_len` / `ints_len` / `floats_len` ( array -- length:Int ); `bytes_get` / `ints_get` ( array index:Int -- value:Int ) and `floats_get` ( array index:Int -- value:Float ); `bytes_set` / `ints_set` ( array index:Int value:Int -- ) and `floats_set` ( array index:Int value:Scalar -- ), an Int converted; `bytes_fill` / `ints_fill` ( array start:Int count:Int value:Int -- ) and `floats_fill` ( array start:Int count:Int value:Scalar -- ); `bytes_move` / `ints_move` / `floats_move` ( src soff:Int dst doff:Int count:Int -- ), overlap-safe; `bytes_resize` / `ints_resize` / `floats_resize` ( array count:Int -- ) (v1.95, see `hresize` in §5). `bytes_read` ( fh:File array start count -- got:Int ) and `bytes_write` ( fh:File array start count -- written:Int ) stream a file; `bytes_to_block` ( array start count -- str:Block ) and `bytes_from_block` ( str:Block -- array ) convert strings; `ints_sort` / `floats_sort` ( array start count -- ) sort a range ascending. An index outside 0 .. len-1, a range past the end, a byte outside 0..255 or a float stored in an Ints stops the program with the word's name; hread and hwrite on a compact array stop too, and are TypeErrors when its type is known.
- Kernels over compact arrays (v1.77), in C and vectorised: `floats_dot` ( left loff right roff count -- sum ), `floats_axpy` ( dst doff src soff count scale -- ) (dst += scale*src), `floats_add` ( dst doff src soff count -- ) (dst += src), `floats_mul` ( dst doff src soff count -- ) (dst *= src), `floats_scale` ( array start count scale -- ), `floats_sum` ( array start count -- sum:Float ), `floats_max` ( array start count -- largest:Float ) and `floats_argmax` ( array start count -- index:Int ), `floats_from_bytes` ( dst doff src soff count scale -- ) (dst = src * scale), `ints_sum` / `ints_max` / `ints_argmax` ( array start count -- sum / largest / index:Int ); every start, count and offset is an Int, and `floats_dot` gives a Float; and `bytes_be32` / `bytes_le32` and `bytes_be16` / `bytes_le16` ( array index -- value ), all unsigned (since v1.87 for the 32-bit ones: 0 .. 4294967295), to read binary headers. Every range is checked; an argmax or max of an empty range stops the program. A kernel is several times faster than the same loop written in Scrooge: write the inner loops of numeric code with them.
- Library loops in C (v2.15): `block_fnv` ( block:Block start:Int count:Int seed:Int -- hash:Int done:Int ), `dict_probe` ( states:Ptr keys:Ptr from:Int mask:Int free:Int key:Unknown -- slot:Int found:Bool ), `block_digits` ( block:Block start:Int count:Int -- value:Int done:Int ) and `block_rfind` ( block:Block start:Int stop:Int value:Unknown -- index:Int ) are the inner loops of the dict and strings lexicons (the dictionary's hash and probe, reading an integer from text, splitting text); a program uses those lexicons' words. `block_rfind` is the index of the last element in [start,stop) equal to value (compared as `=` compares), or -1. A range outside the Block stops the program naming the word.
- Numbers and types: `to_int` ( number:Scalar -- result:Int ) truncates a float toward zero (an integer passes through; NaN, infinity or a float outside the 64-bit range is fatal); `float_to_str` ( number:Scalar decimals:Int -- str:Block ) is the text print_float would print (0-17 decimals); `type_of` ( value:Unknown -- kind:Int ) is 0 for an integer, 1 a float, 2 a Block, 3 a Ptr (a File handle is an integer); `str_to_float` ( chars:Block start:Int count:Int -- number:Float ok:Bool ) reads the decimal number in that range (digits, sign, point, exponent and nothing else) as number and true, or 0.0 and false (v1.84).
- `hnull` ( -- ptr:Ptr ) is a Ptr that refers to nothing, for an absent link in a heap structure: it equals only another hnull (test with "p hnull ="), and hread/hwrite through it are fatal.
- Exit: `exit` ( code:Int -- ) ends the program with that status (0-255), flushing stdout first; like `abort` it never returns, so an if branch ending in it is exempt from branch matching.
- Abort: `abort` ( Block -- ), never returns. Prints "ABORT: " and then its Block argument to stderr as characters and terminates the process with exit status 1. A program whose error lines have a format of their own writes them itself ("f_stderr msg fwrite drop 1 exit"). An if branch whose terminal call is `abort`, `exit`, or a word of the program whose body always ends in one of them (a "die" helper) is exempt from the "branches MUST match in count and type" rule (§10): the checker unifies on the OTHER branch's stack effect/type instead, since the aborting branch never produces a value.

## R8. The library lexicons

User modules: `use "name"` loads the file "name.sg" from the directory of the file that says it, and only when there is none, the library lexicon `name` (a module named like a lexicon replaces it, with a warning); a module in another directory is used by its path from that file (`use "../src/graph"` in probe/p.sg), and the error for a missing module names that path when the module is in a `src` directory beside it (since v2.09). Two modules may use each other; a file that uses itself is refused (since v2.08), and so is a module that uses the program's own file, the one being built (since v2.14): move the words it needs into the module, or into a module both use. A module is ordinary Scrooge: word definitions and its own `use` lines, and no top-level code (since v2.13 top-level code in a used module is a ParseError; before, it ran ahead of the program's). A file calls its own words and the words of the modules and lexicons in its own `use` lines, not those of a module or lexicon that only another file uses (since v2.13; the joined program let a module call them, though the module alone was refused); modules load transitively and once each, and errors, warnings, runtime word chains and `trace` name the module file and its own line (`geo.sg line 2`). A `use` that names neither a lexicon nor a module file is a ParseError. Module names must differ from the library lexicons' names.
Import at file top; names resolve only for imported lexicons. A lexicon may declare types (`#type`, `#enum`, §5): a program that uses it can name them in its own signatures and record fields, but cannot declare a type of the same name. `map`'s handle is an `IntMap`, so a map passed for a Ptr (or a Ptr for a map) is a TypeError; write `m:IntMap` in the words that take one. Each public word is listed with its signature; `library/manifest.sm` has the same signatures with a one-line description of each word, and one `prim` line per primitive. Check it before writing a helper: the word may already exist.
- `util`:
  - `reverse ( block:Block -- reversed:Block )`: Reverses an immutable block.
  - `sum ( block:Block -- total:Unknown )`: Sums scalar elements.
  - `contains ( block:Block target:Scalar -- flag:Bool )`: true if target present.
  - `filter_eq ( block:Block target:Int -- filtered:Block )`: Keeps elements equal to target (order preserved).
  - `index_of ( block:Block target:Scalar -- idx:Int )`: First index equal to target, or -1.
  - `concat ( b1:Block b2:Block -- joined:Block )`: Concatenates two blocks; empty-safe.
  - `block_eq ( b1:Block b2:Block -- equal:Bool )`: Checks element-by-element equality of two blocks.
  - `insert_sorted ( val:Unknown blk:Block -- result:Block )`: Inserts a value into an already-sorted block, preserving order.
  - `block_sort ( blk:Block -- sorted:Block )`: Performs stable sorting on a block.
  - `assert ( ok:Bool msg:Block -- )`: Stop the program with msg (via abort) unless ok is true.
  - `ex_is_text ( block:Block -- text:Bool )`: true when every element of block is a printable character, so to_str shows it in quotes.
  - `expect ( ok:Bool msg:Block -- ok:Bool )`: For #test_ words: ok passes through; when it is false, prints `  expected: msg`.
  - `expect_stop ( msg:Block -- )`: The first thing in a #test_ word whose code must stop the program (comments may come before it): --test runs that test alone and passes it when the program stops with msg in its output or its error output.
  - `expect_eq ( got:Unknown want:Unknown msg:Block -- ok:Bool )`: For #test_ words: got = want (any values, as `=`); when not, prints msg with both values.
  - `expect_near ( got:Scalar want:Scalar tol:Scalar msg:Block -- ok:Bool )`: For #test_ words: |got - want| <= tol; when not, prints msg, both values and tol.
- `strings`: type StrBuf (a Ptr); StrBuf_of ( base:Ptr -- value:StrBuf ); StrBuf_raw ( value:StrBuf -- base:Ptr ).
  - `str_print ( str:Block -- )`: Prints a string (block of ASCII codes) to stdout.
  - `is_digit ( ch:Int -- flag:Bool )`: true if char code is 0-9.
  - `is_space ( ch:Int -- flag:Bool )`: true if char code is space, tab, newline, vertical tab, form feed or CR (32, 9 to 13; v2.26 added 11 and 12, as C isspace).
  - `is_upper ( ch:Int -- flag:Bool )`: true if char code is A-Z.
  - `is_lower ( ch:Int -- flag:Bool )`: true if char code is a-z.
  - `is_alpha ( ch:Int -- flag:Bool )`: true if char code is an ASCII letter (A-Z, a-z).
  - `is_alnum ( ch:Int -- flag:Bool )`: true if char code is an ASCII letter or digit.
  - `is_ident_start ( ch:Int -- flag:Bool )`: true if char code may start a name: a letter or _ (95).
  - `is_ident_char ( ch:Int -- flag:Bool )`: true if char code may continue a name: a letter, a digit or _.
  - `is_print ( ch:Int -- flag:Bool )`: true if char code is printable ASCII, 32 (space) to 126.
  - `is_hex_digit ( ch:Int -- flag:Bool )`: true if char code is 0-9, a-f or A-F.
  - `hex_value ( ch:Int -- value:Int ok:Bool )`: The value 0 to 15 of a hex digit, either case; ok is false (value 0) for any other character.
  - `hex_digit ( value:Int -- ch:Int )`: The lower-case hex digit (character code) of a value 0 to 15.
  - `int_to_str ( value:Int -- str:Block )`: Converts a signed integer to its digit-character block.
  - `int_to_str_pad ( value:Int width:Int -- str:Block )`: Decimal string zero-padded to width characters, the sign counted: -5 3 is -05.
  - `print_fixed ( value:Int decimals:Int -- )`: Print an integer as fixed point with decimals digits after the point: 12345 3 is 12.345.
  - `print_line ( value:Int -- )`: Prints an integer followed by a newline.
  - `str_to_int ( chars:Block start:Int count:Int -- value:Int ok:Bool )`: Signed decimal parse of the count elements from start (a start and a count, as every range is). ok is false when that range is empty, is a bare '-', or holds anything but digits after an optional leading '-' ("12ab" is ok is false, not 12). Past 19 digits the value wraps silently: check the length first when that matters.
  - `fs_matches_at ( hay:Block needle:Block index:Int nlen:Int -- match:Bool )`: true if needle occurs in hay starting exactly at index.
  - `find_sub ( hay:Block needle:Block start:Int -- pos:Int found:Bool )`: First index >= from where needle occurs in hay; found is false if absent.
  - `strbuf_new ( cap:Int -- buf:StrBuf )`: A string builder with room for cap characters; it grows by doubling.
  - `strbuf_len ( buf:StrBuf -- length:Int )`: The number of characters in the builder.
  - `strbuf_add_char ( buf:StrBuf ch:Int -- )`: Append one character code (0..255).
  - `strbuf_add ( buf:StrBuf str:Block -- )`: Append a string (a Block of character codes).
  - `strbuf_add_int ( buf:StrBuf value:Int -- )`: Append an integer in decimal.
  - `strbuf_add_float ( buf:StrBuf number:Scalar decimals:Int -- )`: Append a number with the given decimals (as float_to_str).
  - `strbuf_to_str ( buf:StrBuf -- str:Block )`: The builder's text as a Block.
  - `strbuf_write ( fh:File buf:StrBuf -- written:Int )`: Write the builder's text to fh in one call; returns how many bytes were written.
  - `strbuf_clear ( buf:StrBuf -- )`: Empty the builder, keeping its storage.
  - `strbuf_add_bytes ( buf:StrBuf data:Bytes start:Int count:Int -- )`: Appends count bytes of data from start to buf (StrBuf as a growable byte buffer).
  - `strbuf_bytes ( buf:StrBuf -- data:Bytes count:Int )`: buf's own Bytes and how many of them are in use: valid until the next add, which may replace it when it grows.
  - `str_pad_left ( str:Block width:Int -- padded:Block )`: str padded on the left with spaces to width (unchanged if already as wide).
  - `str_pad_right ( str:Block width:Int -- padded:Block )`: str padded on the right with spaces to width (unchanged if already as wide).
  - `int_to_hex ( value:Int -- str:Block )`: An integer in lowercase hexadecimal; a negative one as its 64-bit pattern.
  - `str_split ( str:Block ch:Int -- parts:Block )`: The pieces of str between the separator ch, in order, empty ones included.
  - `str_to_lower ( text:Block -- lower:Block )`: text with A-Z made a-z; any other byte as it is (ASCII). O(n).
  - `str_to_upper ( text:Block -- upper:Block )`: text with a-z made A-Z; any other byte as it is (ASCII). O(n).
  - `str_eq_nocase ( left:Block right:Block -- equal:Bool )`: true when the two have the same letters, A-Z and a-z alike (SQL's COLLATE NOCASE).
  - `str_cmp_nocase ( left:Block right:Block -- order:Int )`: -1, 0 or 1 as sort_cmp gives for the lower-case forms: an order for text, case ignored.
  - `str_starts_with ( text:Block prefix:Block -- flag:Bool )`: true when text begins with prefix; an empty prefix begins every text.
  - `str_ends_with ( text:Block suffix:Block -- flag:Bool )`: true when text ends with suffix; an empty suffix ends every text.
  - `str_trim ( text:Block -- trimmed:Block )`: text without the spaces, tabs and line ends at either end (is_space).
- `memory`:
  - `hclear ( ptr:Ptr start:Int size:Int -- )`: Set size cells from start to 0.
  - `hloop_fill ( ptr:Ptr start:Int count:Int val:Int -- )`: Set the cells start..stop-1 to val.
  - `hloop_add ( ptr:Ptr start:Int count:Int val:Int -- )`: Add val to each of the cells start..stop-1.
  - `h_find_val ( ptr:Ptr size:Int val:Scalar -- index:Int )`: Scans sequential heap cells for a target value; returns 0-indexed offset or -1.
- `array`:
  - `arr_size ( shape_block:Block -- total_cells:Int )`: Number of cells an array of the given shape holds (the product of the dimensions).
  - `arr_make ( shape_block:Block -- ptr:Ptr )`: Allocate a zero-filled multi-dimensional array of the given shape, e.g. [ 9 9 ] arr_make.
  - `arr_offset ( ptr:Ptr coords_block:Block -- flat_offset:Int )`: The cell index of the element at the given coordinates (row-major).
  - `arr_get ( ptr:Ptr coords_block:Block -- val:Unknown )`: Read the element at the given coordinates.
  - `arr_set ( ptr:Ptr coords_block:Block val:Unknown -- )`: Write the element at the given coordinates.
  - `nth_or_default ( arr:Block idx:Int default:Unknown -- val:Unknown )`: Safely indexes array with default fallback.
- `bitset`:
  - `bs_add ( set:Int index:Int -- set:Int )`: Sets bit index.
  - `bs_test ( set:Int index:Int -- present:Bool )`: true if bit index is set.
  - `bs_union ( left:Int right:Int -- result:Int )`: Bitwise OR.
  - `bs_inter ( left:Int right:Int -- result:Int )`: Bitwise AND.
  - `bs_minus ( left:Int right:Int -- result:Int )`: left with right's bits cleared.
  - `bs_count ( set:Int -- count:Int )`: Number of members (set bits) of the set.
  - `bs_first ( set:Int -- index:Int found:Bool )`: Lowest set bit; found is false if set is empty.
- `list`:
  - `lst_make ( initial_capacity:Int -- ptr:Ptr )`: A new growable list with room for initial_capacity elements before it grows.
  - `lst_get ( ptr:Ptr idx:Int -- val:Unknown )`: The element at index idx (0-based).
  - `lst_set ( ptr:Ptr idx:Int val:Unknown -- )`: Replace the element at index idx.
  - `lst_new_cap ( old_cap:Int -- new_cap:Int )`: Doubles a capacity (or 1 if 0).
  - `lst_grow ( ptr:Ptr -- )`: Reallocates the list's backing storage at double capacity, copying existing elements.
  - `lst_push ( ptr:Ptr val:Unknown -- )`: Grows the list (doubling capacity) when full; never silently drops.
  - `lst_try_push ( ptr:Ptr val:Unknown -- ok:Bool )`: Does not grow; returns false when full instead of pushing (true when pushed).
- `map`: type IntMap (a Ptr); IntMap_of ( base:Ptr -- value:IntMap ); IntMap_raw ( value:IntMap -- base:Ptr ).
  - `map_make ( buckets_size:Int -- table:IntMap )`: A new map from Scalar keys to values with buckets_size buckets (one key per bucket; see map_set).
  - `map_hash ( key:Int buckets_size:Int -- bucket_idx:Int )`: Computes the bucket index for a key.
  - `map_find ( table:IntMap key:Int -- val:Unknown found:Bool )`: Looks up a key; found is false (val=0) rather than a sentinel when absent.
  - `map_get ( table:IntMap key:Int -- val:Unknown )`: Aborts when the key is absent; use map_find if absence is expected.
  - `map_set ( table:IntMap key:Int val:Unknown -- ok:Bool )`: ok is false if the write would clobber a different existing key at that bucket.
- `record`:
  - `rec_make ( size:Int -- ptr:Ptr )`: Allocate a record of size cells (all 0); fields are addressed by offset.
  - `rec_get ( ptr:Ptr field_offset:Int -- val:Unknown )`: Read the field at field_offset.
  - `rec_set ( ptr:Ptr field_offset:Int val:Unknown -- )`: Write the field at field_offset.
- `file`:
  - `f_read ( -- mode:Int )`: Open mode for reading (fopen's mode argument).
  - `f_write ( -- mode:Int )`: Open mode for writing, truncating any existing contents.
  - `f_append ( -- mode:Int )`: Open mode for writing at the end of an existing file.
  - `f_stdin ( -- fh:File )`: The pre-opened standard input handle.
  - `f_stdout ( -- fh:File )`: The pre-opened standard output handle.
  - `f_stderr ( -- fh:File )`: The pre-opened standard error handle.
  - `f_open_read ( path:Block -- fh:File ok:Bool )`: Opens a path for reading; ok is false if it could not be opened.
  - `f_open_write ( path:Block -- fh:File ok:Bool )`: Opens a path for writing, truncating it; ok is false if it could not be opened.
  - `f_open_append ( path:Block -- fh:File ok:Bool )`: Opens a path for appending; ok is false if it could not be opened.
  - `f_write_line ( fh:File str:Block -- ok:Bool )`: Writes a whole string followed by a newline; ok is false if either write fell short.
  - `f_chunk ( -- size:Int )`: Default read chunk size in characters, for a caller driving its own fread loop.
  - `f_next_chunk ( size:Int -- size:Int )`: Chunk growth policy: doubles, capped, so a whole-file read stays linear.
  - `f_read_all ( fh:File -- str:Block )`: Reads to end of input in geometrically growing chunks; one Block slot per character.
  - `f_read_all_bytes ( fh:File -- data:Bytes count:Int )`: Reads fh to its end into Bytes, one byte per element (f_read_all's Block takes 8): the array, trimmed to count. `f_stdin f_read_all_bytes` reads standard input.
  - `f_read_bytes ( path:Block -- data:Bytes count:Int ok:Bool )`: The whole file at path as Bytes and its length; ok is false (an empty array) if it could not be opened.
  - `f_fail ( message:Block -- )`: Writes the message and a newline to stderr and stops the program with exit status 1.
  - `f_read_file ( path:Block -- str:Block ok:Bool )`: Opens, reads to end, closes; ok is false (with an empty result) if the open or close failed.
  - `f_write_file ( path:Block str:Block -- ok:Bool )`: Opens truncating, writes, closes; ok is false if any step failed.
  - `f_append_file ( path:Block str:Block -- ok:Bool )`: Opens for append, writes, closes; ok is false if any step failed.
  - `f_expand_home ( path:Block -- path:Block )`: A leading ~/ (or a lone ~) replaced by $HOME; any other path, or an unset HOME, unchanged.
- `args`:
  - `arg_prog ( -- name:Block )`: The program as invoked, i.e. `0 argv`.
  - `arg_or ( index:Int default:Block -- arg:Block )`: The command-line argument at a C index, or default when there is none; removes the ok flag from the call site.
  - `arg_tail ( -- args:Block )`: Every command-line argument except the program name, in order, as a Block of Blocks (flags and their values included).
  - `arg_find ( name:Block -- index:Int found:Bool )`: C index of the first argument equal to name, searching from 1; found is false when absent.
  - `arg_flag ( name:Block -- found:Bool )`: true when the flag appears among the command-line arguments.
  - `arg_value_or ( name:Block default:Block -- value:Block )`: The command-line argument after the flag, as text; default when the flag is absent or last.
  - `arg_int_or ( name:Block default:Int -- value:Int )`: The command-line argument after the flag as an Int (optional -, digits only); default when absent or not an integer.
  - `arg_float_or ( name:Block default:Float -- value:Float )`: The command-line argument after the flag as a Float ([-]digits[.digits], e.g. -lr 0.02); default when the flag is absent or its value is not a plain decimal.
- `vec`: type Vec (a Ptr); Vec_of ( base:Ptr -- value:Vec ); Vec_raw ( value:Vec -- base:Ptr ).
  - `vec_new ( cap:Int -- vec:Vec )`: A new, empty Vec with room for cap values before it grows.
  - `vec_len ( vec:Vec -- length:Int )`: The number of values.
  - `vec_cap ( vec:Vec -- capacity:Int )`: How many values fit before the Vec grows.
  - `vec_data ( vec:Vec -- ptr:Ptr )`: The cells holding the values (0 .. vec_len - 1), for hsort, hmove and the numeric lexicon; a push may move them, so get it again after one.
  - `vec_reserve ( vec:Vec count:Int -- )`: Room for at least count values; the Vec keeps its cells' slot (hresize), so it may grow inside a region.
  - `vec_push ( vec:Vec value:Unknown -- )`: Appends value, growing the Vec when full (amortized O(1)) in place, so a Vec made before a region may grow inside it.
  - `vec_get ( vec:Vec index:Int -- value:Unknown )`: The value at index; stops the program when index is outside 0 .. vec_len - 1.
  - `vec_set ( vec:Vec index:Int value:Unknown -- )`: Replaces the value at index; stops the program when index is outside 0 .. vec_len - 1.
  - `vec_last ( vec:Vec -- value:Unknown )`: The last value; stops the program when the Vec is empty.
  - `vec_pop ( vec:Vec -- value:Unknown )`: Removes and returns the last value; stops the program when the Vec is empty.
  - `vec_clear ( vec:Vec -- )`: Empties the Vec, keeping its capacity.
  - `vec_from_block ( block:Block -- vec:Vec )`: A Vec holding the elements of block, in order.
  - `vec_to_block ( vec:Vec -- block:Block )`: The values as a Block, in order.
  - `vec_sort ( vec:Vec -- )`: Sorts the values ascending as hsort orders them (numbers by value, strings and rows element by element), stably. A Ptr value (a Vec, a Dict, hnull) stops the program: sort rows as Blocks or #struct values, and turn a NULL into a number first.
  - `sort_by ( ptr:Ptr start:Int count:Int less:Word(Unknown,Unknown--Bool) -- )`: Sorts the n cells of p from off, stably, in the order of the word passed: less ( a b -- f:Bool ) is true when a must come before b and false otherwise, equal elements included (a -1/0/1 comparison is a TypeError: `sort_cmp 0 <` makes it a Bool). `p 0 n 'by_age sort_by`.
  - `vec_sort_by ( v:Vec less:Word(Unknown,Unknown--Bool) -- )`: Sorts the Vec as sort_by does: `v 'by_age vec_sort_by`.
  - `sort_by_ctx ( ptr:Ptr start:Int count:Int ctx:c less:Word(c,Unknown,Unknown--Bool) -- )`: sort_by with a context value the order needs (an ORDER BY's terms): less ( ctx a b -- f:Bool ) is true when a must come before b and false otherwise (a -1/0/1 comparison is a TypeError). Stable (v2.01).
  - `vec_sort_by_ctx ( vec:Vec ctx:c less:Word(c,Unknown,Unknown--Bool) -- )`: Sorts the Vec in place, stable (equal elements keep their order): `rows terms 'row_before vec_sort_by_ctx`, with #row_before ( terms left right -- f ), which takes the context first and returns a Bool, true when left must come before right (not -1/0/1; for equal elements return 0).
- `numeric`:
  - `vec_dot ( left:Ptr loff:Int right:Ptr roff:Int count:Int -- sum:Float )`: The dot product of left[loff..loff+count) and right[roff..roff+count), as a float.
  - `vec_axpy ( dst:Ptr doff:Int src:Ptr soff:Int count:Int scale:Scalar -- )`: dst[doff+k] += scale * src[soff+k] for k < count.
  - `vec_add ( src:Ptr soff:Int dst:Ptr doff:Int count:Int -- )`: dst[doff+k] += src[soff+k] for k < count.
  - `vec_scale ( ptr:Ptr start:Int count:Int scale:Scalar -- )`: ptr[start+k] *= scale for k < count.
  - `vec_sum ( ptr:Ptr start:Int count:Int -- sum:Unknown )`: The sum of ptr[start..start+count) (0 for an empty range).
  - `vec_argmax ( ptr:Ptr start:Int count:Int -- index:Int )`: The index (0..count-1) of the first largest value in ptr[start..start+count); an empty range aborts.
  - `vec_max ( ptr:Ptr start:Int count:Int -- largest:Int )`: The largest value in ptr[start..start+count); an empty range aborts.
  - `vec_be32 ( ptr:Ptr index:Int -- value:Int )`: The big-endian signed 32-bit integer in the four byte cells ptr[index..index+4) (after fread_into).
  - `vec_le32 ( ptr:Ptr index:Int -- value:Int )`: The little-endian signed 32-bit integer in the four byte cells ptr[index..index+4).
- `procinfo`:
  - `proc_line_num ( line:Block start:Int -- value:Int )`: The number in a /proc status line from index start on: digits only, other characters skipped.
  - `proc_status_kb ( key:Block -- kb:Int ok:Bool )`: The value of a /proc/self/status field such as "VmRSS:" (kB); ok is false when absent.
  - `proc_peak_kb ( -- kb:Int )`: Peak resident memory so far (VmHWM) in kB: the figure to report, not VmPeak.
  - `proc_rss_kb ( -- kb:Int )`: Resident memory now (VmRSS) in kB.
- `dict`: type Dict (a Ptr); Dict_of ( base:Ptr -- value:Dict ); Dict_raw ( value:Dict -- base:Ptr ).
  - `dict_new ( count:Int -- dict:Dict )`: A new, empty Dict with room for about count keys before it grows. Keys are integers, strings or other Blocks (a #struct value); they compare as `=` does, so a Block made again with the same elements is the same key.
  - `dict_len ( dict:Dict -- length:Int )`: The number of keys.
  - `dict_cap ( dict:Dict -- capacity:Int )`: The number of slots, for visiting them with dict_slot.
  - `dict_hash ( key:Unknown -- hash:Int )`: The hash of an integer, string or Block key (a Block's elements are hashed in turn); stops the program for a float or a Ptr key.
  - `dict_set ( dict:Dict key:Unknown value:Unknown -- )`: Stores value at key, replacing any value there. A key is an Int, a string or another Block (a #struct), compared by value; a Bytes, Ints, Floats, Vec, Dict, Float or File key is a TypeError (since v2.17): make Bytes a string with bytes_to_block.
  - `dict_find ( dict:Dict key:Unknown -- value:Unknown found:Bool )`: The value at key and true, or 0 and false when key is absent.
  - `dict_get ( dict:Dict key:Unknown -- value:Unknown )`: The value at key; stops the program when key is absent (use dict_find or dict_get_or when it may be).
  - `dict_get_or ( dict:Dict key:Unknown default:Unknown -- value:Unknown )`: The value at key, or default when key is absent.
  - `dict_has ( dict:Dict key:Unknown -- flag:Bool )`: true when key is a key of the Dict.
  - `dict_add ( dict:Dict key:Unknown amount:Int -- )`: Adds amount to the number stored at key (0 when absent): counting.
  - `dict_del ( dict:Dict key:Unknown -- found:Bool )`: Removes key; true if it was there.
  - `dict_slot ( dict:Dict index:Int -- key:Unknown value:Unknown live:Bool )`: Slot index (0 <= index < dict_cap): its key, value and true when it holds one, else 0 0 false. `d dict_cap [times| i | d i dict_slot -> [ k v live ] live when [ ... ] ]`.
  - `dict_keys ( dict:Dict -- keys:Block )`: Every key as a Block, in slot order (no particular order).
- `bitread`: type BitIn (a Ptr); BitIn_of ( base:Ptr -- value:BitIn ); BitIn_raw ( value:BitIn -- base:Ptr ).
  - `br_from_bytes ( array:Bytes start:Int count:Int -- br:BitIn )`: A bit reader over the count bytes of a from start (the Bytes is not copied).
  - `br_from_file ( fh:File size:Int -- br:BitIn )`: A bit reader over the file fh, which reads size bytes at a time as bits are needed.
  - `br_peek ( br:BitIn count:Int -- bits:Int )`: The next count bits (0 to 32) as an Int, least significant first, without consuming them.
  - `br_drop ( br:BitIn count:Int -- )`: Consumes count bits; past the end the missing bits read as 0 and br_over becomes 1.
  - `br_get ( br:BitIn count:Int -- bits:Int )`: The next count bits (0 to 32) as an Int, consumed: the first bit read is bit 0 (DEFLATE order). Past the end: 0 bits and br_over is 1.
  - `br_align ( br:BitIn -- )`: Skips to the next byte boundary.
  - `br_over ( br:BitIn -- flag:Bool )`: true when a read went past the end of the source (check it after a header or a block).
  - `br_at_end ( br:BitIn -- flag:Bool )`: true when no bit is left.
  - `br_pos ( br:BitIn -- position:Int )`: The whole bytes of the source consumed so far.
  - `br_bytes ( br:BitIn dst:Bytes off:Int count:Int -- got:Int )`: From the next byte boundary, up to count bytes into dst at off (a stored block, a trailer); got is less than count at the end of the source.
  - `br_rev ( bits:Int count:Int -- reversed:Int )`: The low count bits of bits in reverse order (a Huffman code packed from its top bit).
- `math`:
  - `pi ( -- value:Float )`: pi, 3.141592653589793.
  - `sin ( angle:Scalar -- sine:Float )`: The sine of an angle in radians, within 1 unit in the last place of C's libm; stops the program for |angle| over 1647099 (2^20 pi/2).
  - `cos ( angle:Scalar -- cosine:Float )`: The cosine of an angle in radians, within 1 unit in the last place of C's libm; stops the program for |angle| over 1647099.
  - `tan ( angle:Scalar -- tangent:Float )`: The tangent of an angle in radians, within 2 units in the last place of C's libm; stops the program for |angle| over 1647099.
  - `atan ( value:Scalar -- angle:Float )`: The arctangent of value, in radians, in -pi/2 .. pi/2, within 3 units in the last place of C's libm.
  - `atan2 ( dy:Scalar dx:Scalar -- angle:Float )`: The angle of the point (dx, dy) from the positive x axis, in radians, in -pi .. pi (dy first, as C's atan2).
  - `div_trunc ( dividend:Int divisor:Int -- quotient:Int )`: The quotient rounded toward zero, as C and SQL divide (-7 2 gives -3; `/` floors, giving -4). A divisor of 0 stops the program.
  - `mod_trunc ( dividend:Int divisor:Int -- remainder:Int )`: The remainder with the sign of the dividend, as C's % (-7 2 gives -1; `mod` floors, giving 1).
- `bytes`:
  - `bytes_find ( data:Bytes start:Int stop:Int ch:Int -- at:Int )`: The first index in [start, stop) holding byte ch, or stop when there is none (a C memchr; with ch 10, the end of a line).
  - `bytes_count ( data:Bytes start:Int stop:Int ch:Int -- total:Int )`: How many bytes in [start, stop) are ch (with 10, the number of newlines).
  - `bytes_line_end ( data:Bytes start:Int stop:Int -- at:Int )`: The index of the newline ending the line that starts at start, or stop; the next line starts one after it (a CR before it is not removed).
  - `bytes_skip_space ( data:Bytes start:Int stop:Int -- at:Int )`: The first index from start that is not a space, tab or line end (32, 9 to 13, as is_space), or stop.
  - `bytes_scan_int ( data:Bytes start:Int stop:Int -- value:Int next:Int ok:Bool )`: A signed decimal integer where it stands at start (optional '-', then digits up to stop or a non-digit): its value, the index after it, ok is false (0, start) when there is no digit. No overflow check.
  - `bytes_to_int ( data:Bytes start:Int count:Int -- value:Int ok:Bool )`: The count bytes from start as a signed decimal integer, as str_to_int reads a string: ok is false when the range is empty, a bare '-', or holds anything but digits after an optional '-'.
  - `bytes_cmp ( left:Bytes lstart:Int lcount:Int right:Bytes rstart:Int rcount:Int -- order:Int )`: -1, 0 or 1 as left[lstart, lstart+lcount) sorts before, equal to or after right[rstart, rstart+rcount): byte by byte, a prefix first (a C memcmp with lengths).
  - `bytes_eq_block ( data:Bytes start:Int count:Int str:Block -- flag:Bool )`: true when the count bytes from start are the characters of the string str (a field against a keyword).
  - `bytes_put_le16 ( array:Bytes index:Int value:Int -- )`: Writes value's low 16 bits at array[index..index+2), low byte first (what bytes_le16 reads).
  - `bytes_put_be16 ( array:Bytes index:Int value:Int -- )`: Writes value's low 16 bits at array[index..index+2), high byte first (what bytes_be16 reads).
  - `bytes_put_le32 ( array:Bytes index:Int value:Int -- )`: Writes value's low 32 bits at array[index..index+4), low byte first (what bytes_le32 reads).
  - `bytes_put_be32 ( array:Bytes index:Int value:Int -- )`: Writes value's low 32 bits at array[index..index+4), high byte first (what bytes_be32 reads).
- `bits32`:
  - `u32 ( value:Int -- low:Int )`: The low 32 bits of value, as an unsigned number 0 .. 4294967295.
  - `not32 ( value:Int -- result:Int )`: The 32-bit complement of value (0 .. 4294967295).
  - `add32 ( left:Int right:Int -- sum:Int )`: left + right modulo 2^32, as hashes and checksums add.
  - `mul32 ( left:Int right:Int -- product:Int )`: left * right modulo 2^32 (the low 32 bits of the product are exact: `*` wraps).
  - `rotl32 ( value:Int shift:Int -- rotated:Int )`: value's low 32 bits rotated left by shift (taken modulo 32).
  - `rotr32 ( value:Int shift:Int -- rotated:Int )`: value's low 32 bits rotated right by shift (taken modulo 32).
- `digest`: type Crc32 (a Ptr); type Md5 (a Ptr); Crc32_of ( base:Ptr -- value:Crc32 ); Crc32_raw ( value:Crc32 -- base:Ptr ); Md5_of ( base:Ptr -- value:Md5 ); Md5_raw ( value:Md5 -- base:Ptr ).
  - `fnv1a ( data:Bytes start:Int count:Int -- hash:Int )`: The 64-bit FNV-1a hash of data[start, start+count) (negative when its top bit is set): a hash for tables.
  - `adler32_update ( sum:Int data:Bytes start:Int count:Int -- next:Int )`: The Adler-32 sum continued over data[start, start+count); start from 1, or use adler32 for one range.
  - `adler32 ( data:Bytes start:Int count:Int -- sum:Int )`: The Adler-32 checksum of data[start, start+count), as zlib computes it.
  - `crc32_new ( -- crc:Crc32 )`: A CRC-32 (IEEE: gzip, zip, PNG) at its start, with its table built; crc32_add feeds it bytes, crc32_value reads it.
  - `crc32_add ( crc:Crc32 data:Bytes start:Int count:Int -- )`: Feeds data[start, start+count) to crc.
  - `crc32_value ( crc:Crc32 -- value:Int )`: The CRC-32 of every byte fed to crc so far (crc is not changed).
  - `crc32_reset ( crc:Crc32 -- )`: Starts crc again, as if new (keeps its table).
  - `crc32 ( data:Bytes start:Int count:Int -- value:Int )`: The CRC-32 (IEEE: gzip, zip, PNG) of data[start, start+count); builds its table each call, so for many pieces use crc32_new.
  - `md5_reset ( md5:Md5 -- )`: Starts md5 again, as if new.
  - `md5_new ( -- md5:Md5 )`: An MD5 (RFC 1321) at its start; md5_add and md5_add_str feed it, md5_finish gives the digest.
  - `md5_add ( md5:Md5 data:Bytes start:Int count:Int -- )`: Feeds data[start, start+count) to md5.
  - `md5_add_str ( md5:Md5 str:Block -- )`: Feeds the characters of str (each 0 .. 255) to md5.
  - `md5_finish ( md5:Md5 -- digest:Block )`: The MD5 digest of everything fed, as 32 lowercase hex digits; md5 is then used up until md5_reset.
  - `md5_hex ( data:Bytes start:Int count:Int -- digest:Block )`: The MD5 of data[start, start+count), as 32 lowercase hex digits.
  - `md5_str_hex ( str:Block -- digest:Block )`: The MD5 of a string's characters (each 0 .. 255), as 32 lowercase hex digits: "abc" gives 900150983cd24fb0d6963f7d28e17f72.
- `heapq`: type Heap (a Ptr); type Pq (a Ptr); Heap_of ( base:Ptr -- value:Heap ); Heap_raw ( value:Heap -- base:Ptr ); Pq_of ( base:Ptr -- value:Pq ); Pq_raw ( value:Pq -- base:Ptr ).
  - `heap_new ( cap:Int -- heap:Heap )`: An empty min-heap of Int with room for cap values; it grows by doubling.
  - `heap_len ( heap:Heap -- length:Int )`: How many values heap holds.
  - `heap_push ( heap:Heap value:Int -- )`: Adds value to heap, O(log n).
  - `heap_peek ( heap:Heap -- value:Int )`: The smallest value, left in place; stops the program when heap is empty.
  - `heap_pop ( heap:Heap -- value:Int )`: Removes and gives the smallest value, O(log n); stops the program when heap is empty.
  - `heap_clear ( heap:Heap -- )`: Removes every value (the room stays).
  - `pq_new ( cap:Int -- pq:Pq )`: An empty priority queue of Int values with room for cap entries: smallest priority first, equal priorities in push order.
  - `pq_len ( pq:Pq -- length:Int )`: How many entries pq holds.
  - `pq_push ( pq:Pq priority:Int value:Int -- )`: Adds value with priority, O(log n).
  - `pq_peek ( pq:Pq -- priority:Int value:Int )`: The priority and value that pq_pop would give, left in place; stops the program when pq is empty.
  - `pq_pop ( pq:Pq -- priority:Int value:Int )`: Removes and gives the entry with the smallest priority (the first pushed among equals), O(log n); stops the program when pq is empty.
  - `pq_clear ( pq:Pq -- )`: Removes every entry (the room stays).
- `percentiles`:
  - `ints_mean ( array:Ints start:Int count:Int -- mean:Float )`: The mean of array[start, start+count) as a Float; stops the program when count is 0.
  - `ints_percentile_sorted ( array:Ints start:Int count:Int pct:Int -- value:Int )`: The pct-th percentile (nearest rank, pct 0 .. 100) of array[start, start+count) already in ascending order, O(1).
  - `ints_percentile ( array:Ints start:Int count:Int pct:Int -- value:Int )`: The pct-th percentile (nearest rank, pct 0 .. 100: the value at rank ceil(pct n / 100)) of array[start, start+count) in any order; sorts a copy.
  - `ints_median ( array:Ints start:Int count:Int -- value:Int )`: The median of array[start, start+count) (the lower middle value when count is even); sorts a copy.


## R9. Static checks and error classes, in full

A name has one meaning in a body, so three errors reject a name that would have two: `AliasRebindsOuter`, a frame inside a loop or map/fold body that binds a name already bound outside it (§2 Scope; it would be a new name for one iteration, and the outer one would never change: carry the value on the stack below the loop instead), or, since v2.05, inside a if, and_then or or_else branch that binds a name bound before the branch (it would last until the branch's `]`: let both branches leave the value and bind it after the if, `x 3 > if [ 1 ] else [ m ] -> [ m2 ]`; the discard name `_` is exempt, in a loop body too since v2.07), `AliasShadowsWord`, a frame alias spelled like one of the program's own words that its file can call, its own or one of a module it uses (until the end of the block the name would be the value, and the word could not be called; since v2.11 a word of a module the file does not use is not hidden, so it does not count), and `ParamNamedLikeWord`, an input named like a word that the body calls (the name would be the call, not the input); rename the alias or the input. These hold in the program's own files; a library word's input and frame names are its own, so a program word spelled like one of them (`#key` beside `use "dict"`) leaves the library word unchanged (since v2.08; before, the library word called it). Warnings (on stderr after ACCEPT, never a rejection): `MutualRecursion` for a loop written as a cycle of tail calls (§3), `ForBounds` (since v2.07) for `n 1 [for|`, a literal upper bound of 1 or less after a computed lower bound (§3), `LargeWord` for a word over 60 tokens or with more than 3 nested conds and loops (a `#test_` word: the nesting only, since v2.14; §2 Small words), `UnusedInput` (since v2.11) for an input that the entry frame binds and the body never reads (bind it to `_` in a written entry frame, `-> [ id _ ]`, when it is not needed), `UnusedWordTemplate` for a word with word parameters that is never called (§2 Word parameters), `NotATest` (since v2.16) for a word named `_test_...` with a test's shape that nothing calls (only `test_...` words are tests), `LikelySwapped` (since v2.17) for a call whose container parameter (Vec, Dict, Ints, Floats, Bytes) gets a value of unknown kind while a parameter that takes any value gets that container (`3 value_of keys vec_push`: two arguments in the wrong order, which would fail only at run time), `SimilarWords` for two or more words of 8 or more tokens that are the same apart from one or two called words (one word taking the difference as a word parameter would do, §2 Word parameters), `ShortName` (since v1.96) for a word of three or more inputs with a one-letter input name (the names are what labels, frame names, ArgumentOrder and error messages use: name each input for what it holds), and `AllocInLoop` (since v1.91) for a word called on every trip of a loop (a times/for/find loop, a map or fold, or a word that calls itself) that allocates heap memory (`hnew`, `bytes_new`, `ints_new`, `floats_new`, a record's `_new`, `vec_new`, `dict_new`, ...) nothing frees, with the chain of calls that reaches the allocation (code that ends the program, a branch ending in `abort`, `exit` or a die word, runs once and is not counted, since v1.92): allocate once before the loop, or put `region [ ]` around one trip's work (§5). Since v1.99 a word every call of which runs inside a region (directly, or through words that are) draws no AllocInLoop: the region frees what it allocated; calls from `#test_` words do not count. An ArityMismatch names the call where the stack runs out, with the inputs it takes, the values it found (named when they come from the word's inputs) and the deepest inputs, which are the missing ones: "The stack runs out at `pa` (line 6), which takes 3 values ( label:Block v:Int n:Int ) and finds 2 ( v:Int n:Int ): the missing one is the deepest, ( label:Block )"; top-level code is checked the same way from an empty stack, so a top-level call with too few arguments is rejected rather than stopping the program with `Fatal: Stack underflow`. When a body leaves more values than its signature gives, the message lists the values left with the line that pushed each: "At the end the stack holds ( z:Z from line 9, Scalar from line 10 ) and the signature gives ( b:Int ): 1 of these is left over" (here a field word took the field's record, not `z`).
A REJECT lists every error found, in source order, and the compiler exits with status 1 (ACCEPT: 0); a build that is rejected removes any earlier binary at the output path, so a stale program is never left to be run by mistake. Words with a stack-effect error are not type-checked, but every other word is, in the same run.
Static checker enforces:
- `ArityMismatch`: Signature vs body net effect mismatch, signature vs frame input count mismatch, or unequal if branches.
- `ArgumentLabel`: A label naming a parameter other than the one its value is passed as, or, with --labels-required N (off by default since v2.37), a call with N or more inputs whose arguments are not all labelled or passed by matching names, or a value of the same distinct type as the container it goes into, unlabelled (§2).
- `NothingRuns` (an error since v2.04): a build of a file that defines words but has no top-level code, so the program would run nothing. `--check-only` accepts such a file (a module has no top-level code), but since v2.14 warns when it defines `#main` and nothing calls it.
- `TypeError`: A distinct type (`#type`, `#enum`, §5) used as another type, compared with another type, or left as a result declared another type; tagged parameter call-site type mismatch (one error per call: each parameter that does not match, by name, then what the callee takes and what the top of the stack holds, deepest first, and, when the same kinds of values are there in another order, "check the order of the arguments"), `block_get` indexing into a `Ptr`, a number or a `File`, an Int and a Float in one operation, a Float or Scalar where an Int is taken or the reverse (§1 Numbers), or a signature declaring an unrecognized type tag (§2).
- `UnknownWordError`: Invocation of an undeclared word or primitive, in a word body or in top-level code. When a library lexicon defines the word, the message names it and the `use` line to add.
- `ParseError`: Unterminated brackets, missing signature parentheses, a `[ ... ]` value containing code (§6), a frame with no `[ names ]` after `->`, a malformed `if`, a `?` (gone since v1.99) or a stray `else` that no `cond` claims, an `end` outside any definition (every one is reported, and one after `] end` says that `end` closes only a definition), an `end` inside an open `[`, or a definition with no `end`. Cond-related ParseErrors report `line L col C` and name the if they concern.
- `ReservedWordIdentifierError`: Reserved word used as a parameter name (an input whose name is a primitive or a reserved word and which the body mentions, since that mention is the primitive; a result so named, since v2.11), a frame alias, or the name of a `#word` definition (when it is not a primitive; see `DuplicateWordError`).
- `DuplicateWordError`: Local `#word` definition shadowing a builtin primitive, or a duplicate local word definition. (A definition named like a `use`-imported lexicon word is the program's own since v2.26: `WARNING ShadowsLibrary` names the lexicon's word, and that lexicon's own words still call theirs. A lexicon template, a word with word parameters such as `sort_by`, and a lexicon type's `T_of`/`T_raw` cannot be shadowed.)

## R10. Hard rules and the reserved words

- Reserved words (never use one as a parameter name or frame alias): use lexicon and or not bool_to_int if cond else map fold select nil cons pair end dup drop swap rot over block_len seed rand exp log pow sqrt floor abs max min to_float bitand bitor bitxor bitshl bitshr bitnot hnew hread hwrite print_char print_int abort hmark hrelease fopen fclose fgetc fputc fread fwrite argc argv clock_ns block_slice bitcount bitctz bitclz hsort print_float getenv freadline fread_into fseek ftell trace hmove hfill exit to_int float_to_str type_of hnull when unless and_then or_else sort_cmp fwrite_from fflush to_str bytes_new bytes_len bytes_get bytes_set bytes_fill bytes_move block_fnv dict_probe block_digits block_rfind ints_new ints_len ints_get ints_set ints_fill ints_move floats_new floats_len floats_get floats_set floats_fill floats_move bytes_read bytes_write bytes_to_block bytes_from_block ints_sort floats_sort floats_dot floats_axpy floats_add floats_mul floats_scale floats_sum floats_max floats_argmax floats_from_bytes ints_sum ints_max ints_argmax bytes_be32 bytes_le32 bytes_be16 bytes_le16 until while region str_to_float freadline_into hresize bytes_resize ints_resize floats_resize call_place.
- Since v2.29 fourteen of them may name a value (an input, a result, a frame name, a loop's names), the primitive then being out of reach in that scope: `min` `max` `pair` `over` `exp` `log` `seed` `exit` `trace` `pow` `abs` `sqrt` `floor` `rand`.
- The old Block-access spellings (`at`, `array_at`, `arr_at`, `list_at`, `block_at`, `array_get`, `list_get`, `record_get`, `array_set`, `list_set`, `record_set`; §4) are not reserved: they may name an input, a frame value or a loop's index or carried value, but not a word (a DuplicateWordError).
- Never shadow your own word names or imported lexicon words with a local definition or alias.
- The `if` condition expression MUST NOT be enclosed in brackets `[ ... ]`.
- `if` branches MUST match in count and type, except when exactly one branch's terminal call is `abort` (or `exit`, or a word that always ends in one of them): that branch is exempt, and the other branch's effect/type is used (§7). An omitted else-branch counts as `[ ]`.
- A `[ ... ]` value contains only literals and other such values (§6).
- `block_get`/`block_set` only on a `Block`; never on a `Ptr` or a number.
- `block_set` may replace a slot's value only with a value of the SAME type — never change shape or type. Enforced by Track 2 wherever both the slot's current type and the incoming value's type are statically known; unchecked when either is `Unknown`.
- Pointers are opaque — no pointer arithmetic (`ptr 1 +`).
- `and`/`or` are eager — guard risky paths with `if`, not `and`/`or`.

## 11. Worked examples

Fold to a number:
```scrooge
#sum ( block:Block -- total:Int )
  0 block [fold| idx acc val _ | acc val + ]
end
```

Map over a block:
```scrooge
#double_all ( block:Block -- doubled:Block )
  block [map| idx val _ | val 2 * ]
end
```

Fold building a block (start value nil):
```scrooge
#copy_reverse ( block:Block -- reversed:Block )
  nil block [fold| idx acc val _ | acc val cons ]
end
```

Tail-recursive loop:
```scrooge
#fact_iter ( n:Int acc:Int -- r:Int )
  n 0 =
  if [ acc ] else [ n 1 - n acc * fact_iter ]
end
#fact ( n:Int -- r:Int )
  n 1 fact_iter
end
```

Float conversion before division:
```scrooge
#avg_calc ( total:Int count:Int -- avg:Float )
  total to_float count to_float /
end
```

Typed-heap-wrapper (confines the `hread` type-erasure boundary to one named word, per §5):
```scrooge
#row_at ( tbl:Ptr idx:Int -- row:Block )
  tbl idx hread
end
```

Abort on an unreachable branch (per §7/§10, the aborting branch is exempt from the if stack-effect match):
```scrooge
#safe_div ( a:Int b:Int -- r:Int )
  b 0 =
  if [ [ 68 105 118 32 98 121 32 122 101 114 111 ] abort ] else [ a b / ]
end
```

Sequential file I/O, whole-file and character-at-a-time (per §12):
```scrooge
use "file"
#count_lines_loop ( fh:File n:Int -- total:Int )
  fh n fh fgetc
  -> [ fh n ch ok ] ok not
  if [ n ] else [ fh n ch 10 = bool_to_int + count_lines_loop ]
end
#copy_file ( src:Block dst:Block -- ok:Bool )
  dst src f_read_file
  -> [ dst text ok ] ok not
  if [ false ] else [ dst text f_write_file ]
end
```

Bound heap growth around a unit of work with `region` (per §5):
```scrooge
#process_query ( -- )
  region [
    10 hnew drop
  ]
end
```

## 12. File I/O

- A `File` is an opaque handle, exactly as a `Ptr` is (§5): the checker rejects
  arithmetic on it, `hread`/`hwrite` through it, and `block_get`/`block_set` into
  it. It is produced only by `fopen` and consumed only by the six file
  primitives. The value is not a memory address and carries no length.
- Open: `path mode fopen -> fh ok`. `path` is a Block of character codes (a
  string literal is exactly that). `mode` is 0 read, 1 write (truncating), 2
  append. ok false means the open failed -- the file does not exist, permission
  was refused, or every openable handle is already in use -- and `fh` must not
  be used. Prefer `library/file.sg`'s named `f_open_read`/`f_open_write`/
  `f_open_append` over a bare mode integer.
- Close: `fh fclose -> ok`. ok false means the handle was already closed, or names
  a standard stream (which this process does not own). Closing flushes.
- Handles 0, 1 and 2 are pre-opened as stdin, stdout and stderr, so the same
  read and write words serve the standard streams; `file.sg` names them
  `f_stdin`/`f_stdout`/`f_stderr`. Output to stdout is buffered: `print_char`,
  `print_int`, `print_float` and writes to handle 1 share one buffer, so they
  stay in order. It is flushed before anything is written to stderr (so an
  error or `abort` message still follows the output before it), before a
  read from stdin (so a prompt is visible), and at exit. A real file stays
  buffered until it is closed or the process exits normally.
- Sequential read, two granularities:
    `fh fgetc -> ch ok`        one character; ok false at end of input (ch=0)
    `fh n fread -> str`        up to n characters as a Block; `str block_len` is how
                               many were actually read, and an empty Block
                               means end of input
    `fh freadline -> line got` the next line, in one pass; the newline is
                               consumed, not returned (a `\r` before it is
                               kept); got=0 only at end of input with
                               nothing read
    `fh p start n fread_into -> got`
                               up to n bytes into heap cells start.. of p, each
                               an integer 0-255; got is how many (0 at end of
                               input). No Block is built, so a large file can
                               be streamed through a fixed heap buffer
  Use `freadline` (or `freadline_into`, into a Bytes) for line-structured text, `fread_into` or
  `fread` for throughput, and `fgetc` only when the read must stop at some
  other delimiter: a Scrooge-level per-character loop pays a word call and a
  `cons` copy per character.
- Sequential write, the same two granularities:
    `fh ch fputc -> ok`        one character; ok false on a write error
    `fh str fwrite -> written` every character of str; written < `str block_len`
                               means the write failed part way
- Partiality is always reported through a Bool or a length, never by
  aborting -- the same convention as `lst_try_push`, `map_set` and
  `str_to_int`. Only an outright protocol violation is fatal: a non-File where
  a File is required, a closed handle, a non-Block path, a negative `fread`
  count, a negative `fseek` position, or a `fread_into` range outside the
  allocation. This mirrors `hread`/`hwrite`.
- Position: `fh pos fseek -> ok` moves to an absolute byte offset (ok false when
  the stream cannot seek, e.g. a pipe; a negative pos is fatal);
  `fh ftell -> pos` is the current offset, -1 when the stream has none.
- Cost model: a file read into a Block costs one Block slot per character, and
  a Block slot is considerably wider than a byte. `f_read_all` materializes an
  entire file that way, which is the right thing for configuration and data
  files and the wrong thing for something far larger than memory -- stream
  such input with `fread` a chunk at a time instead of accumulating it.
- The number of simultaneously open handles is fixed and small (61 beyond the
  three standard streams). Close what you open; exhaustion surfaces as
  `fopen`'s ok false, not as a crash.

## 13. Command-line arguments

- `argc ( -- n:Int )` is the number of command-line arguments, and
  `argv ( i:Int -- arg:Block ok:Bool )` is the i-th one as a Block of
  character codes. A string literal is exactly such a Block, so an argument
  compares and prints like any other string.
- **The indexing is C's, exactly.** `0 argv` is the program as invoked; the
  first real argument is `1 argv`; `argc` counts both, so it is 1 for a
  program run with no arguments. Nothing is re-based: an index means the same
  thing here as in the `argc`/`argv` of the process itself.
- ok false means there is no argument at that index (and the Block is empty). That
  is the ordinary way to ask "was this argument supplied?", so it is a flag
  rather than an abort, exactly as with `fopen`/`fgetc` (§12). A negative index
  is likewise ok false, not an error. An argument that was supplied but is empty --
  `prog ""` -- returns an empty Block with **ok true**: present and empty is not
  the same as absent.
- Only a non-integer index is fatal, matching `hread`/`fread`.
- Nothing is materialized up front. A program that never asks pays nothing;
  one that asks for argument 3 allocates that one string. `library/args.sg`'s
  `arg_tail` is the word that deliberately materializes all of them.
- Arguments are read-only. There is no way to alter them.
- The environment is readable, not writable: `getenv` ( name:Block --
  value:Block ok:Bool ) has argv's shape, ok false and an empty Block for an
  unset variable, ok true and the value (possibly empty) for a set one.
  `library/file.sg`'s `f_expand_home` turns a leading `~/`, or a lone `~`,
  into $HOME, leaving any other path unchanged.
- `library/args.sg` (§8) adds the words worth having on top: `arg_prog`,
  `arg_or` (a total accessor taking a default, so no flag reaches the call
  site), `arg_tail` (the arguments without the program name, as a Block of
  Blocks, for `[fold| ... ]`), and `arg_find` (the C index of the first
  argument equal to a given string -- flag scanning), plus flag parsing:
  `arg_flag` (was the flag given), `arg_value_or` (the argument after the
  flag, or a default when it is absent or last) and `arg_int_or` (that value
  as an integer, or a default when absent or not an integer).

Worked example -- greet each argument, or the world if there are none:
```scrooge
use "args"
use "strings"
#greet_step ( idx:Int acc:Int val:Block ctx:Int -- acc2:Int )
  "Hello, " str_print val str_print 10 print_char acc
end
#main ( -- )
  arg_tail -> [ args ] args block_len 0 =
  if [ "Hello, world" str_print 10 print_char ] else [
    0 args [fold| idx acc val _ | idx acc val 0 :ctx greet_step ] drop
  ]
end
main
```
