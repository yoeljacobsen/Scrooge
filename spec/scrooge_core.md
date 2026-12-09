# Scrooge Core

Scrooge is a postfix, stack-based language written by LLM coding agents and checked statically: a program either passes the checker or is rejected. This file holds the rules a program needs; the full specification (`spec/scrooge_spec_v2_22.txt`, "the Reference") holds every detail. `scroogec_fast --check-only FILE.sg` checks a file, `--explain CLASS` prints the rule behind an error or warning class, and `--lookup NAME` a word's signature.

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
- Float: a 64-bit IEEE double. A literal with a point or an exponent is a Float: `0.0`, `3.14`, `-0.5`, `314e-2`.
- String: `"Hi"` is a Block of character codes, `[ 72 105 ]`. A backslash escapes the next character: `\n` 10, `\t` 9, `\r` 13, `\"` 34, `\\` 92; any other `\c` is c itself (`"\0"` is the one character `0`). A string may span lines; the line breaks are part of it.

### Types

| Tag | What it is |
|---|---|
| `Int` | 64-bit signed integer |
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
- `+ - * / min max` take two numbers of one kind and give that kind (`7 2 /` is the Int 3, `7.0 2.0 /` the Float 3.5). The comparisons take two numbers of one kind and give an Int flag. An Int with a Float is a `TypeError`: for a Float x write `x 2.0 *`, not `x 2 *`.
- The remainder `\`, the bit words, indexes, counts, sizes, loop bounds and flags (`and`, `or`, `not`, a test's result) are Ints.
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

A frame's scope runs to the end of the enclosing block: in `-> [ x ] A B` both A and B, and any later frame, see `x`; consecutive sibling frames inherit names they do not shadow, and a trailing `cond` sees the active names. A cond branch ends at its `]`, and nothing after it can reach inside. A loop or map/fold body is the same for each iteration.

A name has one meaning in a body, so these are errors:

- `AliasRebindsOuter`: a frame inside a loop or map/fold body, or inside a cond, when, unless, and_then or or_else branch, that binds a name bound before it. In a loop the value would be new for one iteration and the outer one would never change: carry the value as loop state (section 3). In a branch, let both branches leave the value and bind it after the cond: `x 3 > cond [ 1 ] else [ m ] -> [ m2 ]`. `_` is exempt.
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

A call with 4 or more inputs (`--labels-required N` changes 4; 0 makes labels optional everywhere) must have every argument checked, or it is an `ArgumentLabel` error. So is an unlabelled value of the same distinct type as the container it goes into (a Vec pushed into a Vec: write `vs v :value vec_push`).

```scrooge
#clear_row ( cells:Ptr start:Int width:Int -- )
  cells start :start width :count 0 :value hfill
end
3 hnew -> [ p ]
p :ptr 0 :index 5 :value hwrite
p 1 2 clear_row
p 0 hread print_int
```

Rejected: `hfill` takes 4 inputs and `0` and `width` are not checked (`ArgumentLabel`).

```scrooge-rejected
#clear_row ( cells:Ptr start:Int width:Int -- )
  cells start width 0 hfill
end
3 hnew 0 2 clear_row
```

`WARNING ArgumentOrder` marks a name passed in the position of another parameter of that name: two names swapped (`b a sub` where `sub` takes ( a b )), or one name in another's place (`data path f_write_file`, which takes ( path str )). It is not given for the operators (`+ - * / \ = < min bitand` ...), whose inputs ( left right ) name positions, nor, for one name in another's place, for a word's call to itself (`b a b \ gcd`). Give your words parameter names that say what each input holds, as the primitives and library do (`vec_set ( vec index value )`); label an argument (`path :str`) when the order is meant.

### Word parameters

A word may take other words as its last inputs, each declared `Word(types--types)` with the types separated by commas and no spaces: `step:Word(Ptr,Int--)`. The inputs are bound by the implicit entry frame. In the body `step` calls the word passed, and `'step` passes it on to another word that takes a word parameter. A call passes word references written directly before it: `p 3 'add_step each_cell` (a primitive too: `'min`).

- The effect of the word passed must match the declaration (`TypeError`), for a library word too.
- A one-letter lowercase type is a type variable: it takes the type the passed word has there, and the call checks its value against it. With `vec_sort_by_ctx ( vec:Vec ctx:c less:Word(c,Unknown,Unknown--Int) -- )` and `#before ( graph:G left:Int right:Int -- f:Int )`, `rows g 'before vec_sort_by_ctx` needs g to be a G.
- A reference anywhere else, or a call without its references, is a `ParseError`.
- Each distinct set of words passed compiles as an ordinary word, named like `each_cell<add_step>` in messages. There are no function values at run time: a word cannot be stored in a variable, a Block or the heap.
- A word with word parameters that is never called is checked only for its names (an unknown word is an `UnknownWordError`) and draws `WARNING UnusedWordTemplate` (except in a program whose module's own test calls it).
- A `less` word for a sort gives a flag that is 1 when its first value comes first: end it with `sort_cmp 0 <`, not `sort_cmp` (`WARNING ThreeWayLess`).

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
- A word `#test_name ( -- ok:Int )` is a test. `scroogec_fast --test FILE` runs every test word FILE defines, prints `PASS` or `FAIL` for each, and exits 1 if any failed. No word may call a test (`TestWordCalled`); top-level code may. A word named `test_...` with another shape is a `ParseError`. A program's check and build leave out the tests of the modules it uses; check those with `--check-only MODULE`, `--test MODULE` or `--test --deep MAIN`.
- In tests, use the util lexicon's `expect ( ok msg -- ok )`, `expect_eq ( got want msg -- ok )` and `expect_near ( got want tol msg -- ok )`, which return their flag and print what failed. Combine several checks with `and`, one `and` per check after the first, so the test leaves one flag. A test whose code must stop the program begins with `"msg" expect_stop` (and only there); the run's time limit and the rest are in Reference section 2.

```scrooge
use "util"
#sq ( x:Int -- y:Int ) x x * end
#test_sq ( -- ok:Int )
  3 sq 9 "3 squared" expect_eq
  0 sq 0 = "0 squared" expect and
end
```

### Small words

Build programs from words that each do one job. A word of up to 60 tokens is fine when it does one job; where it does two, make each a word named after what it does. `WARNING LargeWord` marks a word over 60 tokens or with more than 3 nested conds and loops; a data literal or a string counts as one token, a cond ladder (`a cond [ .. ] else [ b cond [ .. ] else [ .. ] ]`) as one level, and a `#test_` word has only the nesting limit. A small word that does not recurse is compiled in place and costs no call.

## 3. Control flow and loops

### cond

`flag cond [ true-body ] else [ false-body ]`. The flag is an unbracketed expression and an Int: 0 is false, any other number true. A flag of another type (an enum value, a Block, a Float) is a `TypeError` here and for `when`, `unless`, `and_then` and `or_else`: compare an enum with a member (`cmd Cmd_open =`), test a Block's length (`b block_len 0 >`).

- Both branches must have the same net stack effect, count and types (`ArityMismatch` otherwise). A branch whose terminal call is `abort`, `exit`, or a word of the program whose body always ends in one of them (a "die" word) is exempt: the other branch's effect is used.
- The else-branch may be omitted: `flag cond [ body ]` is `flag cond [ body ] else [ ]`, so the body must leave the stack as it found it. A cond with both branches empty is a `ParseError`; one empty branch is allowed.
- The cond ends with its last `]`. An `else` anywhere else is a `ParseError`. `end` closes only a definition: an `end` written to close a cond ends the word there, and the error names the `]` it should have been.
- A choice among several cases is a ladder: `a cond [ .. ] else [ b cond [ .. ] else [ .. ] ]`.

```scrooge
#sign ( n:Int -- s:Int )
  n 0 < cond [ -1 ] else [ n 0 > cond [ 1 ] else [ 0 ] ]
end
#safe_div ( a:Int b:Int -- r:Int )
  b 0 = cond [ "divide by zero" abort ] else [ a b / ]
end
-5 sign 7 2 safe_div + print_int
```

Rejected: a cond flag that is a Block (`TypeError`).

```scrooge-rejected
#nonempty ( b:Block -- f:Int )
  b cond [ 1 ] else [ 0 ]
end
```

### when, unless

`a when [ body ]` runs the body when a is nonzero, `a unless [ body ]` when a is 0. The body's net effect must be 0 and nothing is left. An empty body is a `ParseError` (there is no early return, so the lines after it always run).

```scrooge
#report ( n:Int -- )
  n 0 < when [ "negative" abort ]
  n print_int
end
3 report
```

### and_then, or_else, select

`a and_then [ b ]` is the value of b when a is nonzero, else 0; `a or_else [ b ]` is 1 when a is nonzero, else the value of b. b runs only when needed and must leave exactly one value. `and` and `or` evaluate both sides, so guard an access with `and_then` (`WARNING EagerGuard` marks `and`/`or` whose right side reads an element after a check). `vt vf flag select` is vt when flag is nonzero, else vf; both operands are always evaluated.

```scrooge
#starts_with ( b:Block x:Int -- f:Int )
  b block_len 0 > and_then [ b 0 block_get x = ]
end
nil 7 starts_with 10 20 1 select + print_int
```

### Counted loops

```text
n [times| i | body ]           body runs n times, i = 0, 1, ..., n-1
lo hi [for| i | body ]         i = lo, lo+1, ..., hi-1 (half-open)
a0 b0 n [times| i a b | body ] the loop carries a and b
```

- n, lo and hi are Ints (a Float or Scalar is a `TypeError`; a value of unknown kind that is not an integer stops the program). Zero iterations when n <= 0 or hi <= lo.
- Two literal bounds with lo >= hi (`16 1 [for|`) are a `ParseError`; count down with `15 [times| k | 15 k - -> [ i ] ... ]`. A literal count of 0 or less right before `[times|` is a `ParseError` too. A literal upper bound of 1 or less after a computed lower bound (`n 1 [for|`) draws `WARNING ForBounds`.
- Carried state is named after the index. The names are bound, deepest first, from the values just below the bound(s), and the body must leave exactly their next values, deepest first. A carried name is fresh: it may not repeat a name bound outside the loop.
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

`n [find| i | c ]` leaves the first i in 0..n-1 for which c is true, or -1, and stops there (`10 [find| i | i i * 30 > ]` is 6). c leaves one flag and takes nothing from below it. Test "none matched" with `0 <` and "one matched" with `0 >=`; comparing the result directly with 0 by `=`, `!=`, `>` or `<=` is a `FindCompare` error (bind the index first to ask about index 0).

```scrooge
#has_space ( text:Block -- f:Int )
  text block_len [find| i | text i block_get ' ' = ] 0 >=
end
"a b" has_space print_int
```

### Recursion

Other loops are words that call themselves. A call in terminal position (the word's last call, or the last call of a cond, when or unless branch that ends the word) is a jump that keeps no memory per trip. Words that call each other in terminal position form a loop too when every word of the cycle takes its state as inputs; a cycle through a word without inputs nests one call per trip and draws `WARNING MutualRecursion`. Any other call nests one level, and the program stops at 65,536 nested calls with `Fatal: Max frames exceeded`: keep a recursion as deep as the input on a Vec instead.

```scrooge
#fact_iter ( n:Int acc:Int -- r:Int )
  n 0 = cond [ acc ] else [ n 1 - n acc * fact_iter ]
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
- per field, record first and value last: `State_grid ( record index -- grid )`, `State_grid_set ( record index grid -- )`, and for a number field an adder, `State_grid_add ( record index amount -- )`; a count-1 field has no index (`State_kids ( record -- kids )`); a field named record or index makes the parameter self or idx;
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
s State_next hnull = print_int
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
#is_union ( t:Tk -- f:Int ) t Tk_kind Kw_union = end
Tk_new -> [ t ]
t Kw_union Tk_kind_set
t is_union print_int
Kw_count print_int
```

Rejected: an Int compared with a Kw (`TypeError`).

```scrooge-rejected
#enum Kw select from where union end
#record Tk kind Kw 1 Kw_select val Int 1 0 end
#bad ( t:Tk -- f:Int ) t Tk_val Kw_union = end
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

A `[ ... ]` written as a value (anything but a cond branch, a when/unless/region body, a loop or a map/fold) is a data literal. It may hold only literals (numbers, strings, `nil`) and other such `[ ... ]`, nested to any depth: `[ 1 [ 2 3 ] "ab" nil ]`. Anything else inside (a word, a name, a binding, a cond) is a `ParseError`. Build a Block from computed values with `cons` or `pair`, or `block_set` on a literal of the right shape. Cond branches and loop and map/fold bodies are code and nest freely.

```scrooge
#make_pair ( x:Int y:Int -- p:Block ) x y pair end
[ 1 [ 2 3 ] "ab" nil ] block_len 3 4 make_pair 1 block_get + print_int
```

Rejected: a name inside a data literal (`ParseError`).

```scrooge-rejected
#make_pair ( x:Int y:Int -- p:Block ) [ x y ] end
```

## 7. Primitives

The ones a program uses most, by group. `--lookup NAME` gives any word's signature and parameter names; Reference section 7 has the rest.

**Stack.** `dup ( v -- v v )`, `drop ( v -- )`, `swap ( a b -- b a )`, `rot ( a b c -- b c a )`, `over ( a b -- a b a )`. Their results are Unknown: prefer frame names.

**Arithmetic.** `+ - * /` and `\` (remainder) ( left right -- result ). With two Ints, `/` rounds down and `\` is the matching remainder, with the divisor's sign: `-7 2 /` is -4, `-7 2 \` is 1, `7 -2 \` is -1 (C truncates instead). With Floats `/` divides as floats; `\` needs Ints. Division or remainder by 0 is fatal; Int `+ - *` wrap on overflow. `min max ( left right -- result )` and `abs ( number -- result )` keep the kind.

**Compare and logic.** `= != < > <= >=` give an Int flag; two numbers compared are of one kind. `=` and `!=` also compare Blocks element by element (so strings), Ptrs by identity, and values of different kinds as unequal, but between a Block or Bytes and a value of another known kind they are a `TypeError`. `<` and `>` take numbers only; order Blocks and strings with `sort_cmp ( left right -- order )`, -1, 0 or 1 (numbers before Blocks, Blocks element by element, a prefix first). `and or ( left right -- flag )` are eager; `not ( flag -- result )`.

**Bits** (Ints). `bitand bitor bitxor ( left right -- result )`, `bitnot ( value -- result )`, `bitshl bitshr ( value shift -- result )`, value first (`1 k bitshl` is 2^k); `bitshr` is logical; a count of 64 or more gives 0, a negative count is fatal, and a literal count outside 0..63 before the shift is a `TypeError`. `bitcount bitctz bitclz ( value -- count )`; `bitctz`, `bitclz` of 0 are 64.

**Conversion and math.** `to_float ( number:Scalar -- result:Float )`; `to_int` truncates toward zero and `floor` rounds down (`-2.5 floor` is -3), both ( number:Scalar -- result:Int ) and fatal on NaN, infinity or a float outside 64 bits. `exp log sqrt ( number:Scalar -- result:Float )`, `pow ( base exponent -- result:Float )`; trigonometry is the `math` lexicon. `rand ( -- number:Float )` is uniform on [0, 1); `seed ( value:Int -- )` restarts it, and an unseeded run is `0 seed`'s.

**Blocks.** `nil ( -- [] )`, `cons ( block value -- result )` (value in front), `pair ( first second -- block )`, `block_len ( block:Block -- length )` (on a Bytes, Ints, Floats or Vec, a `TypeError`), `block_slice ( block start count -- slice )` (clamped; a count <= 0 gives an empty Block), `block_get`, `block_set`.

**Heap.** `hnew hread hwrite hmove hfill hresize hnull hmark hrelease` (section 5); `hsort ( ptr start count -- )` sorts cells stably in `sort_cmp`'s order (a cell holding a Ptr is fatal).

**Compact arrays.** Bytes, Ints and Floats hold raw elements and are types of their own; the array comes first. `bytes_new ints_new floats_new ( count -- array )` (zeros), and for each prefix `_len ( array -- length )`, `_get ( array index -- value )`, `_set ( array index value -- )` (a Floats takes a Scalar), `_fill ( array start count value -- )`, `_move ( src soff dst doff count -- )`, `_resize ( array count -- )`. An index or range outside the array, a byte outside 0..255 or a float stored in an Ints stops the program; `hread`/`hwrite` on one stop too, and are `TypeError`s when its type is known. Also: `bytes_to_block`, `bytes_from_block`, `ints_sort`, `floats_sort`, `bytes_read`, `bytes_write`, C kernels for inner loops (`floats_dot`, `floats_axpy`, `floats_sum`, `floats_argmax`, `ints_sum`, ...), and `bytes_be32`-style header reads.

**Output.** `print_char ( ch -- )`, `print_int ( value:Int -- )` (a Float is a `TypeError`), `print_float ( number:Scalar decimals:Int -- )` (0 to 17 decimals), `to_str ( value -- str:Block )` (any value as text), `trace ( value -- )` (to stderr, with its line). `str_print` is in the `strings` lexicon.

**Ending.** `abort ( msg:Block -- )` prints `ABORT: ` and msg to stderr and exits with status 1; `exit ( code:Int -- )` exits with code (0 to 255), flushing stdout. Neither returns. A fatal error prints `Fatal: ...` and the running words, innermost first, and exits with status 70.

**In the Reference.** Files (`fopen fclose fgetc fputc fread fwrite freadline freadline_into fread_into fwrite_from fflush fseek ftell`; section 12), `argc argv getenv` (13), `clock_ns`, `call_place`, `type_of`, `float_to_str`, `str_to_float`, `block_fnv`, `dict_probe`, `block_digits`, `block_rfind` (7).

## 8. Lexicons and modules

- `use "name"` at the top of a file loads a library lexicon (`util`, `strings`, `vec`, `dict`, `file`, `args`, `math`, ...); names resolve only for lexicons the file uses. Calling a lexicon word without its `use` is an `UnknownWordError` that names the `use` line to add.
- When no lexicon is called `name`, `use "name"` loads `name.sg` from the directory of the file that says it (or a path: `use "../src/graph"`). A `use` that names neither is a `ParseError`. Module names must differ from the lexicons' names.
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
| `ArityMismatch` | a body's net effect against its signature, an entry frame's count against the inputs, unequal cond branches, a frame or loop body taking values from below its reach |
| `TypeError` | a wrong argument type at a call; Int with Float, or Scalar where Int or Float is taken; a distinct type used as another; `block_get` into a Ptr, number or File; an unknown tag |
| `ArgumentLabel` | a label naming another parameter; an unchecked argument of a call of 4 or more inputs; an unlabelled value of its container's distinct type (section 2) |
| `UnknownWordError` | a call to a word that does not exist here (or is private to another module) |
| `ParseError` | unbalanced brackets, a signature without parentheses, code in a data literal, `->` without `[ names ]`, a malformed `cond`, a stray `else`, an `end` outside a definition or inside an open `[`, a definition with no `end`, and the other forms named in sections 2 to 6 |
| `ReservedWordIdentifierError` | a reserved word (section 10) as a frame name, a result name, an input the body mentions, or a definition's name |
| `DuplicateWordError` | a definition with the name of a primitive, a used lexicon's word or another program word |
| `AliasRebindsOuter`, `AliasShadowsWord`, `ParamNamedLikeWord` | section 2, scope |
| `FindCompare`, `RegionEscape`, `TestWordCalled` | sections 3, 5, 2 |
| `NothingRuns` | a build of a file with words and no top-level code (`--check-only` accepts it, and warns when `#main` is never called) |

Warnings, on stderr after ACCEPT, never reject: `UnusedInput`, `UnusedName`, `ArgumentOrder`, `UnusedWordTemplate`, `ThreeWayLess`, `LargeWord` (section 2), `EagerGuard`, `ForBounds`, `MutualRecursion` (3), `AllocInLoop` (5), and:

- `NotATest`: a word named `_test_...` with a test's shape that nothing calls.
- `LikelySwapped`: a container parameter (Vec, Dict, Ints, Floats, Bytes) gets a value of unknown kind while a parameter that takes any value gets the container (`3 value_of keys vec_push`).
- `SimilarWords`: two or more words of 8 or more tokens that differ only in one or two called words (one word with a word parameter would do).
- `ShortName`: a word of three or more inputs with a one-letter input name.

## 10. Hard rules

- Reserved words, never a parameter name or frame alias: `use lexicon and or not cond else map fold select nil end when unless and_then or_else until while region`, and every primitive whose name is a word (`dup`, `hnew`, `print_int`, `bytes_get`, `call_place`, ...) except `block_get` and `block_set`. The full list is in Reference section 10.
- Never shadow your own words or imported lexicon words with a definition or a frame name.
- A `cond` condition is never in brackets.
- `cond` branches match in count and type, except a branch whose terminal call is `abort`, `exit` or a word that always ends in one; an omitted else counts as `[ ]`.
- A `[ ... ]` value contains only literals and other such values.
- `block_get`/`block_set` only on a Block, never on a Ptr or a number.
- `block_set` never changes a Block's shape or a slot's type.
- No pointer arithmetic (`ptr 1 +`).
- `and`/`or` are eager: guard risky reads with `cond` or `and_then`, not `and`/`or`.

## Where to look next

- `spec/scrooge_spec_v2_22.txt`, the Reference: section 8 for the library lexicons and their signatures (also `library/manifest.sm`), 12 for file I/O, 13 for command-line arguments and the environment, 7 for every primitive, 9 for the full text of each error and warning, 11 for worked examples, and sections 1 to 6 for every detail this file leaves out.
- `spec/scrooge_skill.md`: the method, how to decompose, name, build, test and debug a program.
- `spec/scrooge_cheatsheet.md`: the language on one screen.
