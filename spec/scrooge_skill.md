# Skill: Writing Correct Scrooge (v2.38)

Operational guide for writing Scrooge that passes static verification and runs right. The specification defines the language; this guide is the method: how to learn it, how to build a program in it, the patterns that work, and how to debug.

---

## 0. How to Learn Scrooge

Learn the language from its documents and from small experiments, in this order (the README's "Start here" gives sizes):

1. **The rules**: `spec/scrooge_spec.md`, Part I, once, end to end: each rule with an example and the error it gives. Part II is the reference (every primitive, the library in section R8, every error class, files, arguments): look things up there. The spec is normative: when this guide and it disagree, it wins.
2. **This guide, sections 0 to 2f**: the method, small words, frames, how stack effects add up, loops, a state record, the shape of a large program and what to avoid. Coming from Go, read 0e. The later sections when the task reaches them.
3. **The library through its index**: section 0d, and `library/vec.sg` as an example of a lexicon. **Look every word up before you use it**: `compiler/scroogec_fast -L library --lookup hwrite` prints `hwrite ( ptr:Ptr index:Int value:Unknown -- )` and what it does. It knows primitives, library words (and the lexicon to `use`), types and constructs (`--lookup fold`), and, given your file as well, your own words. `--apropos sort order` finds words by what they do. Look before writing a helper: sorting, a growable vector, a hash map, string conversion, argument parsing, bit counts and file reading already exist.
4. **The cheat sheet** (`spec/scrooge_cheatsheet.md`): all of it on one screen. Keep it at hand, and read it again after your context is compacted.
5. **A program like yours**: `examples/wavstat/` or `examples/tiny/`, with its design notes (`examples/wavstat/DESIGN.md`, `examples/tiny/DESIGN.md`).
6. **Check yourself**: the ten programs in `learn/`. Predict what each prints, then run it; a wrong prediction is a rule to read again. Then run `scroogec_fast --init` in your project directory and fill in the `This project` section of the `AGENTS.md` it writes: build and run commands, the command line the task asks for, what is done and what is next (your coding agent reads that file at every request and after its context is compacted, when the rest of what you read is gone). The language rules most often broken are already in it, each example checked against the compiler.
7. **When a build is rejected**, `--explain ArityMismatch` (any class the message names) gives the rule, a wrong example and the corrected one, and `--stack WORD FILE` prints the stack at the end of each line of a word, with names and types: the line where it stops being what you meant is the bug. **When a rule is unclear**, write a 3-line program that tests exactly that question, check it (`--check-only`) and run it. A probe answers in seconds and is always right; reasoning about stack effects in your head often is not.

Learn from the documents and your experiments, not from the compiler's internals: do not read the generated C (`--dump-c`) or the compiler's source to work out what Scrooge means. The documents are meant to be complete; where they are not, a probe program is the right way to find out, and a note in your friction log is the right way to report the gap.

---

## 0b. How to Build a Program

**For a program with a tree in it** (a parser, an interpreter, a query engine), read `examples/patterns/patterns.sg` too: an expression parser and evaluator that shows the patterns of section 2e.

**A whole program built this way:** `examples/wavstat/` (a WAV file reader: four modules, a state record, a buffer read as a stream, an error line of its own, tests and stop tests in every module) and `examples/wavstat/DESIGN.md`. Read it before designing yours; copy its shape. A program with a tree in it (a parser, an interpreter, a query engine): `examples/tiny/` and `examples/tiny/DESIGN.md` (an interpreter in six modules: tokens, a tree with kinds, recursive descent, an evaluator, errors with line and column, a region per run; its last section lists the steps of a change, a new operator or statement).

**Design top down.** Before writing code, write the program's structure as a short outline: the main loop, the data it keeps (as `#record` layouts, section 3), and the few words each part needs, with their signatures. A signature is a promise the checker enforces, so choosing them first is most of the design.

**Name the library words of each layer in the design.** For every layer, write down which library words it will use, found in section 0d, with `--apropos` and `--lookup`: reading a file in blocks, bits, numbers from bytes, a list, a table, sorting, text, arguments and the stop on bad input all exist. A layer with no library word next to it is one you are about to write yourself: look again first.

**Implement bottom up, in small increments.** Build the lowest layer first (parsing a number, one record accessor, one helper), and make it pass `--check-only` and its `#test_` words (`--test`, section 1) before building on it. Then the next layer, tested the same way. Never write several hundred lines and compile them for the first time together: the first error hides the design problem behind it.

**Run the whole program early.** As soon as the lowest layers pass their tests, write `main` and make the program run end to end on the simplest input (a header only, an uncompressed case, one record), printing what it has; then add the remaining cases one at a time, each with its test. A program that first runs at the end has every integration error at once.

- Test each layer with `#test_` words and `--test` (section 1), and keep them passing as you go.
- Split a large program into user modules (section 6d): one file per layer, each with its own test program.
- While iterating, check with `--check-only` and `--test`, which build nothing to time. Build every program you run with the default level (`-o prog prog.sg`): `-O0` builds faster but runs 10 to 40 times slower, and two benchmark runs timed an `-O0` build by mistake (541 s against 35 s for the same engine). The compiler prints a note on every `-O0` build.
- After an interruption or a reset of your context, re-read `spec/scrooge_cheatsheet.md` before writing more code: the rules you had in mind may not have survived it.
- Keep a running note of what is done and what is next, so a long task survives an interruption.

---

## 0c. Standard Library Rules

1. **Do not reinvent library words**: check `library/manifest.sm` before writing a helper. Import lexicons with `use "<lexicon>"` (e.g., `use "util"`).
2. **Your own modules**: `use "name"` loads the file "name.sg" from the directory of the file that says it (section 6d); a module named like a library lexicon takes its place, with `WARNING ModuleShadowsLexicon`, so give a module beside a lexicon you use another name; a probe in `probe/` says `use "../src/name"`.

---

## 0d. Which Words for Which Job

Before writing a helper of your own, look here: the library has the ones programs most often wrote for themselves (a whole-input reader, a line end, an integer scan, `die`, character classes, C's division, a byte buffer, a heap, percentiles, MD5 and CRC-32), and a word of yours named like one (`die`, `read_stdin`, `memchr`) draws `WARNING LibraryWord` naming it. Look each one up (`--lookup NAME`) before using it; `--apropos TERMS` finds the rest. Without a compiler at hand, section R8 of the spec gives every library word's signature and what it does (`str_split` keeps empty fields, `dict_add` counts from 0). The labels below are each word's own parameter names, which differ from word to word (`bytes_read` calls its Bytes `array`, `br_bytes` calls it `dst`): take them from `--lookup`.

| job | words (lexicon to `use`) |
|---|---|
| read a whole file or standard input | `path f_read_bytes` (data count ok) or `f_stdin f_read_all_bytes` (data count): Bytes, one byte a character (file); `f_read_file` gives a Block, 8 bytes a character |
| scan bytes: lines, fields, numbers | `bytes_line_end`, `bytes_find`, `bytes_count`, `bytes_skip_space`, `bytes_scan_int` (value next ok), `bytes_to_int`, `bytes_cmp`, `bytes_eq_block` (bytes) |
| read a large or binary file as a stream | `path f_open_read`, then `fh :fh buf :array 0 :start n :count bytes_read` into one Bytes made once (`n bytes_new`), until it gives 0; `fclose` |
| read text a line at a time | `fh freadline`, or `fh a freadline_into` into a Bytes |
| numbers from and into bytes | `a i bytes_le16`, `bytes_le32`, `bytes_be32` (unsigned); `a i value bytes_put_le32`, `bytes_put_be16` ... (bytes) |
| bits of a stream, least significant first (DEFLATE, gzip, PNG) | `fh 65536 br_from_file` or `a start n br_from_bytes`, `br n br_get`, `br n br_peek`, `br n br_drop`, `br br_align`, `br br_over` (bitread) |
| write bytes or text | `bytes_write`, `f_write_file`, `fwrite`; build text or bytes with `strbuf_new`, `strbuf_add`, `strbuf_add_int`, `strbuf_add_bytes`, `strbuf_write`, `strbuf_bytes` (strings): one growable Bytes, no buffer of your own |
| a growable list, sorting | `vec_new`, `vec_push`, `vec_get`, `vec_sort_by` with a word `'less`, `sort_by` (vec); `vec_sort_by_ctx` when the order needs a value, such as an ORDER BY's terms (`less ( ctx a b -- f )`) |
| smallest first: a heap, a priority queue | `heap_new`, `heap_push`, `heap_pop`, `heap_len` (Ints); `pq_push ( pq priority value )`, `pq_pop` gives priority and value, ties in push order (heapq) |
| a table by key (Int or string) | `dict_new`, `dict_set`, `dict_get_or`, `dict_has` (dict) |
| numbers in bulk | `ints_new`, `floats_new`, `bytes_new`; `floats_dot`, `floats_axpy`, `floats_from_bytes` (in C) |
| mean, median, p50 / p90 / p99 | `ints_mean`, `ints_median`, `ints_percentile ( array start count pct )` nearest rank, `ints_percentile_sorted` (percentiles) |
| hashes and checksums | `md5_str_hex` and `md5_hex` (32 hex digits), `crc32`, `adler32`, `fnv1a` over a Bytes range; `crc32_new`/`crc32_add` and `md5_new`/`md5_add` in pieces (digest) |
| 32-bit unsigned arithmetic | `u32`, `add32`, `mul32`, `not32`, `rotl32`, `rotr32` (bits32); `bitand`, `bitxor`, `bitshl`, `bitshr` (logical) are primitives, and `*` wraps |
| angles | `sin`, `cos`, `tan`, `atan`, `atan2 ( dy dx )`, `pi` (math); `exp`, `log`, `sqrt`, `pow` are primitives |
| text | `int_to_str`, `str_to_int`, `float_to_str`, `str_split`, `find_sub`, `str_print`, `str_trim` (strings) |
| characters | `is_digit`, `is_space`, `is_alpha`, `is_alnum`, `is_ident_start`, `is_ident_char`, `is_print`, `is_hex_digit`, `hex_value`, `hex_digit` (strings) |
| division as C and SQL do it (toward zero) | `div_trunc`, `mod_trunc` (math); `/` and `mod` floor |
| command-line arguments | `1 "" arg_or` (the first), `"-v" arg_flag`, `"-n" 10 arg_int_or`, `"-lr" 0.01 arg_float_or`, `"-o" "out" arg_value_or` (args) |
| state shared by many words | one `#record`, made once, passed first to every word (section 2d) |
| stop on bad input with your own message | `"msg" f_fail` (file): the line to stderr, exit status 1 (`abort` prints `ABORT: ` first); test it with a stop test (`"msg" expect_stop`, util) |
| time and memory | `clock_ns`, `proc_peak_kb` (procinfo) |
| memory per unit of work | `region [ ... ]` frees what the body allocated |

Three small programs show these words at work, each one file with its tests, every word one job: `examples/tokens/tokens.sg` (text into tokens: character literals, `[find|`, an `#enum`, token arrays in one record), `examples/wordfreq/wordfreq.sg` (a file a line at a time, counting with a Dict, a table of rows sorted by `vec_sort`, stopping on bad input through `f_fail`) and `examples/matvec/matvec.sg` (a kernel on Floats, `floats_dot` against a loop, a word passed as a parameter, timing with `clock_ns`). `examples/wavstat/` is a whole program in modules.

---

## 0e. Coming from Go (or C, or Python)

You already know how to structure a program; most of it carries over. This table gives the Scrooge shape for what you would write in Go, and the trap each one hides. `examples/patterns/patterns.sg` shows most rows in one program that runs.

| in Go | in Scrooge | the trap |
|---|---|---|
| `type T struct` (mutable, shared) | `#record T`, made with `T_new`, passed first to every word that uses it (section 2d) | a getter takes the record its field belongs to, not one that contains it |
| a small value type, compared with `==` | `#struct T` (immutable; `=` and sorting compare field by field) | updates make a new value (`T_with_f`) |
| `const ( A Kind = iota ... )` | `#enum Kind a b end`, members `Kind_a`, `Kind_b` | keep kinds an enum everywhere; never store or compare them as numbers |
| `switch k { case A: ... }` | a if ladder on the members: `k Kind_a = if [ ... ] else [ k Kind_b = if [ ... ] else [ ... ] ]` | no ranges (`k 10 <`) and no reliance on member order |
| an interface, a tagged union, an AST node | one `#record` with a kind field and fields named for what they hold, used by the kinds that need them (`Node` in the patterns example) | no generic fields (`a b c`) whose meaning depends on the kind |
| `func f() (T, error)` | `( value ok )`: `ok 0 =` means it failed; keep the message and position in the state record (`fail` in the patterns example) | use or pass on every `ok`; drop one with `_` only where a comment says why |
| `log.Fatal(msg)` | `msg f_fail` (file): the line to stderr, exit status 1 | test it with a stop test (`"msg" expect_stop`) |
| `panic` on a broken invariant | `ok msg assert` (util) | |
| `for ... { if c { break } }` | `until [ c ]` first in a counted loop's body, `n [find| i | c ]` (or `blk [find| i v | c ]` over a Block's elements) for "the first i where", or a word that calls itself | no `done` flag carried through the loop |
| `return` early from a function | an if whose branches each finish the word | a deep nest of ifs is two words |
| `[]T`, `append`, `len` | `Vec`: `vec_new`, `vec_push`, `vec_get`, `vec_len` (vec) | `vec_get` gives `Unknown`: pass it to a word that declares the type |
| `[]int`, `[]float64`, `[]byte` of fixed size | `Ints`, `Floats`, `Bytes` | |
| `map[string]T` | `Dict`: `dict_set`, `dict_get_or`, `dict_has` (dict) | keys are Ints, strings or other Blocks; a Bytes is not a key |
| `string`, `s == t`, `s[i:j]` | a Block of character codes, `s t =`, `s i j i - block_slice` | `"a"` is a Block; `'a'` is the Int 97 |
| `strings.Builder` | `StrBuf`: `strbuf_new`, `strbuf_add`, `strbuf_to_str` (strings) | |
| garbage collection | `region [ ... ]` around each unit of work (a query, a record, a line) | a heap value made inside cannot leave it; numbers and Blocks can |
| a function value, a strategy | a word parameter: `#sort_rows ( rows:Vec less:Word(Unknown,Unknown--Int) -- )`, called as `rows 'by_name sort_rows` | resolved when compiling; a word cannot be stored in a variable |
| a package | a module file, `use "name"` (section 6d) | one layer per module; arrows point down |
| `x_test.go` | `#test_` words in the module, run with `--test`; `--test --deep MAIN` runs every module's | |
| `a / b` on ints (toward zero) | `/` rounds down: `-7 2 /` is -4 | `div_trunc` and `mod_trunc` (math) for C's or SQL's rule |

---

## 1. Decompose into Small Words

**The rule: one word, one job.** Every word does one thing you can name in a few words, and its name says what (section "Names" below). A word of up to 60 tokens is fine when it does one job: a parser step that reads a token, checks it and builds a node is one job, and cutting it into three words that pass the same four values along costs more than it saves. Split where a word does two jobs (it computes something and also prints it; it decides a case and also carries out a loop over a table): each job becomes a word named after it, with its own test. A decision among several cases is one if ladder, `kind 1 = if [ .. ] else [ kind 2 = if [ .. ] else [ .. ] ]`, which the checker counts as one level of nesting (since v1.97); a branch inside a branch (an if inside an if's true branch, a loop inside a branch) is where a second word usually belongs. The compiler warns `LargeWord` over 60 tokens or 3 levels; since v2.37 that is a hint, not a limit: a large word that does one job may stay.

**Names carry the meaning the stack does not.** In Scrooge a value has no name while it is on the stack; the only names a reader, the checker and you yourself get are the word's name and its parameters' names. So both must say what they are, every time:
- **Word names say what the word does,** in words: `parse_select`, `md5_round`, `row_matches`, `put_cell`. A module prefix is fine (`px_`, `md5_`); after it comes the step, not an abbreviation of it. `_gat`, `_sat`, `_gst`, `_rk` save four letters and cost the next reader (you, an hour later) the whole body.
- **Parameter names say what each input holds:** `( cells:Ptr row:Int value:Int )`, not `( t:Ptr r:Int v:Int )`; `( md5:Md5 index:Int word:Int )`, not `( m:Md5 i:Int x:Int )`. A parameter's name is what a label is checked against, what a frame name is matched with, what ArgumentOrder compares, and what every TypeError and ArityMismatch prints: `parameter 'x' expects Int` tells you nothing, `parameter 'count' expects Int` tells you which value is wrong.
- **The checker warns `ShortName`** (since v1.96) on a word of three or more inputs with a one-letter input name: that is where arguments get passed in the wrong order. Treat it as you treat `LargeWord`: rename, then go on. Short names stay fine for loop indexes and frames inside one small word.

This is measured, not taste. In one SQL run, 76% of 1,693 parameters had one or two letters, after this guide had asked for meaningful names. The words where ArityMismatch and TypeError struck had the same short names, and the run's silent MD5 bug was `m ia m id _gat _sat`, a call whose names told nothing.

Build every program from small words, each doing one job, and combine them into larger ones. A small word is easy to reason about (its stack effect fits in your head), easy to test on its own, and the checker's messages about it point at a line you can see. A word of a hundred tokens is none of these: when it is wrong, you debug the whole of it.

**Two beliefs to drop, both measured false:** (1) "a call to a helper word inside a hot loop costs time, so hot code must be one big word": a call to a small word is compiled in place (a two-read helper in a loop run 20 million times: 25 ms named against 19-21 ms written inline); (2) "a word parameter is an indirect call": it is resolved when the program is compiled, and each word passed makes its own copy of the word that takes it, so there is no call through a value at all. Agents that believed these wrote words of 300 to 550 tokens and kept duplicated loops; neither is needed.

**Small words cost nothing.** A call to a word that does not recurse and is small (at most about 60 tokens, counting the small words it calls in turn) is compiled as that word's body in place: no call, its values stay in registers, and a counted loop that calls it keeps its fast heap access (section 10, `--loops`). So never inline a helper by hand for speed; measure first if in doubt. A recursive word, and every word in a `--profile` build, is a real call.

**Sizes.** Up to 60 tokens and 3 levels of nesting, a if ladder counting as one. `--words FILE` lists every word with its size in tokens, counted exactly as `LargeWord` counts (brackets and `?` are not tokens, a data literal is one). The checker warns (`WARNING LargeWord`) about a word over 60 tokens or with more than 3 nested conds and loops: split it where it does two jobs; one that does one job may stay (since v2.37). A `#test_` word has no token limit (since v2.14): a test is a list of checks, so keep the checks of one case together; only the nesting limit applies to it.

**The workflow, a word at a time:**
1. Top down (section 0b): write the list of words with their signatures, from the program's outline down to the smallest steps. The top word should read like the outline: a short sequence of calls.
2. Bottom up: write the lowest word, and next to it (in the same module, or in a test file that `use`s it) a test word, `#test_name ( -- ok:Bool )`, that runs it on an input whose answer you worked out by hand.
3. Run the tests: `compiler/scroogec_fast -L library --test src/stats.sg` builds the file with its top-level code replaced by a run of every `#test_` word and prints `PASS`/`FAIL` for each (exit status 1 if any failed). `expect ( ok msg -- ok )`, `expect_eq ( got want msg -- ok )` and `expect_near ( got want tol msg -- ok )` from the util lexicon print what went wrong and return the flag, so several combine with `and`: one `and` after each check but the first, so the test leaves one flag (`test_bits` in section 2d). A word that stops the program on bad input is tested with a test that begins `"msg" expect_stop`: `--test` runs it alone and passes it when the program stops with msg in its output or its error output (`#test_bad ( -- ok:Bool ) "not a number" expect_stop "x1" parse_or_die drop false end`). A runtime fault (an index out of range, a stale Ptr) exits with status 70, a program's own `abort` or `1 exit` with 1. Under `--test` the program runs with no arguments (`argc` is 1), so test a word that reads options by passing it the arguments as a Block, not through `argv`.
4. Only when the word passes, write the word that uses it, and its test. Keep every test passing as you go. A program's `--check-only` and build leave out its modules' tests, so check those with `--test --deep MAIN` (every module's tests) before you finish.

`examples/colstats/` is a complete program written this way: `examples/colstats/stats.sg` (statistics words with their tests), `examples/colstats/readnums.sg` (reading a file of numbers) and `examples/colstats/colstats.sg` (the top, a sequence of calls).

**A word's inputs are names already.** Use them directly: `#dist2 ( x:Int y:Int -- d:Int ) x sq y sq + end` binds `x` and `y` as if it began with `-> [ x y ]` (spec section 2, Implicit entry frame). Write `-> [ ... ]` yourself only for values computed inside the body, and give inputs names that are not words (an input named like a word that the body calls is an error, `ParamNamedLikeWord`; so is a frame alias named like one of your words, `AliasShadowsWord`).

**Frames are flat.** A frame's body is the rest of the block, never bracketed (spec section 2): `-> [ a b ] a b + -> [ s ] s s *` binds `a b`, then `s`, without nesting either. A `[ ... ]` right after the names is a value: `3 hnew -> [ p ] [ 2 4 7 ]` binds p and pushes the Block [ 2 4 7 ].

**Share a skeleton, not a copy.** When two words differ only in one step (two training loops, a minimum and a maximum), write the shared part once with a word parameter and pass the step: `#_reduce ( cells:Ptr count:Int pick:Word(Scalar,Scalar--Scalar) -- result:Scalar ) cells 0 hread count [times| i best | best cells i hread pick ] end`, then `#st_min ( cells:Ptr count:Int -- least:Int ) 'min _reduce end` (spec section 2, Word parameters). Each use compiles as its own word, so a word parameter costs nothing; the effect of the word passed is checked at the call.

**Private helpers.** In a module, a word whose name starts with `_` (`#_sq_dev`) is visible only in that file, so helpers do not crowd the program's namespace and two modules can each have their own `_step`.

**State travels in records.** When several words need the same five values, keep them in a `#record` and pass it: the getters are small words, so reading a field costs no call. A getter consumes the Ptr like any word taking an input: `tb TB_bcnt` leaves only the field, so a call that needs the record and one of its fields pushes the record twice: `tb tb TB_bcnt tb_apply` (with `tb` a frame name, each mention pushes it again). A field's offset word takes no record: `Tab_cols_off` is the cell where the field starts, so write `Tab_cols_off`, not `t Tab_cols_off`.

**Comments nest, so braces in comment text must pair.** `{ ... }` comments nest (spec section 1), so a lone `}` in the prose (`{ the } ends here }`) closes the comment, and the rest of the line is read as code (as unknown words). Write braces in comment text in pairs, or not at all.

**Recognise a word that is too large:** more than one job in its comment ("reads, parses and sums"), more than about five names in its frames, the same few lines repeated with different fields (make those lines a word taking the field), or a loop body you cannot describe in one sentence (make the body a word).

---

## 2. Name Values with Frames; Avoid Stack Gymnastics

Use names, not stack shufflers (`dup`, `drop`, `swap`, `rot`, `over`, the only five that exist). A word's inputs are names already: write them in the body (`#avg ( s:Int n:Int -- m:Float ) s to_float n to_float / end`) and the word binds them itself, so do not begin a body with `-> [ s n ]` (an error since v2.12; a written entry frame only renames inputs or binds an unused one to `_`). Name an intermediate result with a frame where it is made: `p n st_mean -> [ m ]`, then use `m` to the end of the block. Names keep their static types; shufflers produce `Unknown`. A frame binds at most 64 names; for more state, use a `#record`.

- **Unbracketed `if` Conditions**: Write `flag if [ true_branch ] else [ false_branch ]`. Do NOT place brackets `[` `]` around the condition expression `flag`. When there is nothing to do on the false path, drop the else-branch: `flag if [ true_branch ]` (the true branch must then have net effect 0). An if ends with its `]`; there is no closing `?` or `end` (`end` closes only a definition).
- **Clean Single-Frame Scoping**: In helper words, decompose complex steps into top-level helper words:
  ```scrooge
  use "util"
  #copy_block ( blk:Block -- copy:Block )
    nil blk [fold| idx acc val _ | acc val cons ] reverse
  end
  ```

---

**Label the arguments whose order is easy to get wrong.** `x :name` after a value says which parameter it is for, and the checker holds you to it: `p :ptr 0 :index 5 :value hwrite`, `src :src 0 :soff dst :dst 0 :doff n :count hmove`. Labels are optional (since v2.37): write them where several inputs share a type, so a swap would still type-check (`fh ptr 0 :start 4096 :count fread_into`, `rows row :value vec_push`); a parameter whose type no other parameter has (the one Ptr, Bytes, Dict or Float among Ints) needs none, since a swap there is a TypeError. `--labels-required N` brings back the older rule: a call with N or more inputs must have every argument labelled or passed by a name equal to the parameter's, and a value of the same type as the container it goes into must be named. In a loop that passes a step word's results back to itself, name the step's results like its inputs: `#step ( i:Int acc:Int -- i:Int acc:Int )`. Then the recursive call `i acc step loop` is checked by name. `--unchecked-calls FILE` lists the calls whose arguments are neither labelled nor named. A swapped pair of names (`b a sub` for `sub ( a b )`), or one name in the place of another parameter of that name (`data path f_write_file`, which takes `( path str )`), draws the warning ArgumentOrder.

**Labels need meaningful parameter names** (section 1, "Names carry the meaning the stack does not"). The primitives and the library name every parameter for what it is (since v1.95): `vec_set ( vec index value )`, `hwrite ( ptr index value )`, `bytes_fill ( array start count value )`, `bitshl ( value shift )`, `- ( left right )`; give your own words the same, and the labels you write read as documentation (`t :cells 1 :row 7 :value put_cell`). A label checks; it does not name: after `d Dec_hf :h` there is no `h`, so bind the value with `-> [ h ]` to use it again.

## 2b. How Stack Effects Add Up

The checker counts, for every word, how far each token moves the stack, and rejects a body whose total differs from its signature. These are the rules it applies, which cost earlier agents the most rebuilds:

- **A frame pops.** `-> [ a b ]` takes the top two values off the stack (net -2) and names them. Names stay in scope to the end of the enclosing block, so a later frame binds only NEW values: `-> [ s n ] ... s n foo -> [ r ] ... s n r ...`. Re-listing a name that is still in scope, as in `-> [ s n ] ... -> [ s n r ]`, pops two more values, which are often not there; a name bound again on purpose (`-> [ x ] x 10 * -> [ x ]`) is legal and hides the first. Many examples re-push before re-binding (`-> [ a ] a a f -> [ a b ]`); that is one style, not a requirement.
- **`if` consumes its flag,** and each branch is measured from there. Both branches must have the same net effect: `x 0 < if [ 0 ] else [ x ]` is +1 either way. A branch without an else must be net 0. A branch whose last call is `abort` or `exit` is exempt. A branch may consume values below it (a word's parameters), but only if the other branch has the same net effect: `if [ drop ] else [ ]` is rejected (-1 against 0), while `if [ drop 0 ] else [ ]` is fine (0 and 0).
- **`and`/`or` evaluate both sides.** To guard a test that would fail on bad input, use `and_then`: `b block_len 0 > and_then [ b 0 block_get x = ]` evaluates the access only for a non-empty Block and is 0 otherwise; `a or_else [ b ]` is 1 when a is true and evaluates b only otherwise. Their body leaves exactly one value.
- **`if` without `else` is a statement**: `x 0 < if [ "negative" str_print ]` runs the body when the flag is true (`not if`: when it is false) and leaves nothing; the body's net effect is 0.
- **A fold's start value goes before its Block**, like a loop's carried value (since v2.07): `0 b [fold| i acc v _ | acc v + ]`, `nil b [fold| i acc v _ | acc v cons ]`; with a context, `0 ctx b [fold| i acc v ctx | .. ]`. The fold takes the Block, the context and the start, and leaves the last accumulator (net -1, or -2 with a context). A context name the body never uses is refused: write `_`.
- **A call has its signature's effect**, a word's call to itself included: in `#count ( n:Int -- )`, the body `n 0 = if [ ] else [ n 1 - count ]` is -1 for the entry frame that binds n, then 0 for the if (its else-branch pushes `n 1 -`, +1, and the call `count` takes it, -1), total -1 as the signature says.
- **Record accessors:** a field with a count above 1 takes an index, `s i v Name_field_set` and `s i Name_field`; a count-1 field does not, `s v Name_field_set` and `s Name_field` (the record first and the value last, as every setter).
- When a word is rejected with `ArityMismatch`, the message lists the stack depth at the end of each line of the body, relative to entry: the first line whose depth is not what you intended is where the stray value is.
- **Errors are reported at the call.** When the stack runs out, the message names the call, the inputs it takes and what it found: ``The stack runs out at `pa` (line 6), which takes 3 values ( label:Block v:Int n:Int ) and finds 2 ( v:Int n:Int ): the missing one is the deepest, ( label:Block )``. Push the missing value before the others. A TypeError at a call shows what the callee takes beside what the stack holds (deepest first); "check the order of the arguments" means the right values are there in the wrong order: `5 p 0 hwrite` for `p 0 5 hwrite`. One rule fixes most of these: every word that stores into something (a heap cell, a Block, a collection, a file) takes it first and the value last.

---

## 2c. Counted Loops

For a fixed number of iterations, use a counted loop instead of a helper word:

```scrooge-fragment
0 10 [times| i sum | sum i + ]                 { sum 0..9: leaves 45 }
0 1 20 [times| i a b | b a b + ] drop          { two carried values: leaves fib(20) }
board 0 81 [for| cell | board cell 0 Board_cells_set ]   { carries nothing: net 0 }
9 [times| row | 9 [times| col | row 9 * col + ... ] ]    { nested: the inner body sees row }
```

- `n [times| i | body ]` runs i = 0..n-1 and takes one bound; `lo hi [for| i | body ]` runs i = lo..hi-1 and takes two.
- **What a loop carries is named after the index** (since v1.97, the one form): `0 10 [times| i sum | sum i + ]`. The names after the index are bound, the deepest first, from the values just below the bound(s), and the body leaves their next values, deepest first, and nothing else. After the loop the final values are on the stack. A loop with no carried names leaves the stack as it found it; a body that takes a value from below the loop without naming it is an ArityMismatch ("takes 1 value from below the loop"). This is what lets you write a loop without counting stack positions: inside the body, `sum` is the running total, by name.
- A carried name is a new name, not one bound outside the loop: `0 -> [ s ] 5 [times| i | s i + -> [ s ] ] s` is rejected (`AliasRebindsOuter`), because a frame cannot update a name. Name the value the loop carries instead: `0 5 [times| i s | s i + ] -> [ s ]`. An if branch is the same (since v2.05): `x 3 > if [ 1 -> [ m ] ] else [ ]` is rejected; let both branches leave the value, `x 3 > if [ 1 ] else [ m ] -> [ m2 ]`.
- It is faster than the equivalent tail-recursive word (a plain C loop; carried values stay in registers) and has no depth limit.
- **Stopping early**: `until [ c ]` or `while [ c ]` as the first thing in the body ends the loop before a trip; c sees the index and the carried names (`0 100 [times| i sum | until [ sum 20 > ] sum i + ]`), and `n [find| i | c ]` leaves the first index whose c is true, or -1 (`v vec_len [find| i | v i vec_get k = ]`; over a Block's elements `blk [find| i x | x k = ]`); test it with `0 <` (none) or `0 >=` (found), never `0 =`, which asks whether index 0 matched (a FindCompare error since v2.06). Write these instead of a helper word whose only job is to stop a loop, and instead of a "found" flag carried to the end: a search is a `[find|`.

## 2d. A State Record Threaded Through Small Words

A program with state (a decoder, a parser, a simulation) keeps it in one `#record`, made once, and passes it to every word: one value on the stack instead of many. Each word takes the record first, reads the fields it needs, and sets the fields it changes. A bit reader:

```scrooge
use "util"
#record Rd
  buf Bytes 1 rd_buf
  pos Int 1 0
  bits Int 1 0
  nbits Int 1 0
end
#rd_buf ( -- buf:Bytes ) 4 bytes_new end
#rd_byte ( rd:Rd -- byte:Int )
  rd Rd_buf rd Rd_pos bytes_get
  rd 1 Rd_pos_add
end
#rd_bit ( rd:Rd -- bit:Int )
  rd Rd_nbits 0 = if [ rd rd rd_byte Rd_bits_set rd 8 Rd_nbits_set ]
  rd Rd_bits 1 bitand
  rd rd Rd_bits 1 bitshr Rd_bits_set
  rd -1 Rd_nbits_add
end
#rd_bits ( rd:Rd count:Int -- value:Int )
  0 count [times| i value | value rd rd_bit i bitshl bitor ]
end
#test_bits ( -- ok:Bool )
  Rd_new -> [ rd ]
  rd Rd_buf 0 181 bytes_set
  rd 3 rd_bits 5 "low 3 bits of 181" expect_eq
  rd 5 rd_bits 22 "high 5 bits" expect_eq and
  rd Rd_pos 1 "one byte read" expect_eq and
end
```

- A field word takes the record its field belongs to: `rd Rd_pos`, never a record that contains it. Reading a field of a nested record is two calls, `z Z_t T_base`, and a mention of `z` with no call to take it is left on the stack (the ArityMismatch lists it with its line).
- A word that changes the record leaves nothing for it (`rd_bit` gives only the bit): the caller still has `rd`.
- A number field gets an adder (since v1.97): `rd 1 Rd_pos_add` reads, adds and writes back, where `rd rd Rd_pos 1 + Rd_pos_set` needs the record twice.
- A field with a Bytes, Ints, Floats, Vec or Dict takes a word that makes it (`rd_buf`), run once by `Rd_new`; nothing is allocated per call after that, so memory stays bounded.
- Before calling a word of another module, read its signature (`--words MODULE`, or `--show NAME MAIN`): a wrong guess costs a rejected build. A library word's source is `--show NAME` (since v2.11), for the order in which it calls a word you pass it.

## 2e. The Shape of a Large Program

A program of a few thousand lines (an interpreter, a query engine, a decoder) is still built as section 0b says; what changes is that a later reader (another agent, or you after your context is reset) has to find its way in it and change it safely. That reader trusts what it can see at the place it changes. So keep every rule visible where it applies, and make a wrong change fail loudly: at the checker, or in a test. `examples/patterns/patterns.sg` (an expression parser and evaluator, 220 lines) shows each pattern below in code that runs and is tested; read it before designing a program with a tree in it.

- **Kinds are an `#enum`, and stay one.** Node kinds, token kinds, statement kinds, states: `#enum Kind number add sub mul div end`. Store them in fields of the enum type (`kind Kind 1 Kind_number`), pass them as that type, and compare with the members (`kind Kind_add =`). Then a kind added later cannot be confused with a number, and `--lookup Kind_add` finds it.
- **One record for the nodes of a tree**, with a kind field and a field for each thing a kind holds, named for it: `value`, `left`, `right`, `name`, `args`. A field means the same for every kind that uses it; a kind that needs something new gets a new field, not a reused one. Make each kind with its own word (`number_node`, `operator_node`), so the fields a kind uses are written down once.
- **Dispatch is one if ladder on the members**, one branch per kind, each a call to the word for that kind, or one line when the work is one line (`apply_operator` in the patterns example). Put the ladder in one word and the work in the words it calls; a later kind is then one branch and one word. Never dispatch on ranges of kind numbers or on the order of members: those break, silently, when a kind is added.
- **Results go on the stack.** An evaluator word takes a node and leaves its value (`eval_node ( node -- result ok )`). Do not keep values on a stack of your own (an array and a top index): every word then has to leave that stack exactly as deep as it found it, the checker cannot check it, and a value left behind is a silent bug.
- **Failure is a result.** A step that can fail returns `( value ok )`, and its caller checks `ok` before using the value; the message and the position of the first failure go into the state record (`fail` in the patterns example). Every message says where (a line, a column, a statement number). At the top, one word turns a failure into the program's error line.
- **No mode flags.** A field that changes what a word does elsewhere (an "aggregating" or "in a subquery" flag in the state record) means a reader of one word cannot tell what it does. Pass what differs as an input, or write two words.
- **A region per unit of work**: a query, a record, a line (`calculate` in the patterns example). Memory stays bounded and nothing has to be freed by hand.
- **Modules in layers, arrows pointing down**: text in, tokens, syntax tree, evaluation, the program's top. A module uses only the ones below it. A lower module never does the work of a higher one (a parser that also executes what it parsed).
- **Tests from source text.** Test the parser and the evaluator by feeding text and checking the answer (`check_value` in the patterns example); a test that builds a tree by hand breaks when the tree changes, and tests less. Write a test for each rule that is easy to break: the order something must be done in, a NULL or a zero, a negative division.
- **A DESIGN.md that matches the code.** It names the modules, the records and enums, and each module's job, with the words as they are spelled in the code. Update it in the same step as the change that makes it wrong; a reader believes it before it reads the code.

---

## 2f. Patterns to Avoid

Each of these was found in programs of thousands of lines written by agents, and each made the next change hard or let a wrong one pass silently. Do the right-hand column instead.

| avoid | why | instead |
|---|---|---|
| kinds as numbers, dispatch by range (`k 10 < if ...`), kinds computed (`base level 2 * +`) | adding or renumbering a kind misroutes without any error | an `#enum` and a ladder on its members (section 2e) |
| one generic field read differently by each kind (`a b c d`, `i1 i2`) | a reader cannot tell what a field holds without the kind; a write to the wrong one passes | fields named for what they hold |
| `Unknown` heap cells as the program's values, read with casts | every read is unchecked; a wrong kind is found at run time, or never | records, structs and typed arrays; `Unknown` only at a container's edge |
| a stack of your own (an array and a top index) for intermediate values | a branch that leaves one value too many is not an error; a reset hides it | values on the data stack, returned by the words that compute them |
| a mode flag in the state record that changes what words do | a word's meaning depends on code far away | an input, or two words |
| several values packed into one integer (`table * 256 + column`) | every reader must decode it; a value past the limit collides silently | a `#struct` or two fields; pack only bulk data where memory has been measured, behind a pair of named words |
| character codes as numbers (`40 need_punct`) | `40` says nothing | character literals: `'(' need_punct` |
| unexplained constants (`100000 - size`) | the next change cannot tell which constant to adjust | a named word (`#pinned_bonus ( -- score:Int ) 100000 end`) and a comment that says why |
| superseded code left in place (an old planner, an earlier parser) | a reader cannot tell which one runs, and may fix the wrong one | delete it in the change that replaces it; version control keeps it |
| debug output in the finished program (`dbg_` words, prints) | it changes the output, and it hides in the logic | a `-v` flag read once (section 6c), or `trace` while debugging, removed after |
| trial code shipped in the program (a probe of guessed formats) | the program depends on guesses no one remembers | keep probes in `probe/`; put what they found in the program, with a comment |
| one word that does three jobs, or a helper that needs six inputs | it cannot be tested or changed one job at a time | one word, one job (section 1), state in a record |
| a test that cannot fail (it checks a value it just set, or a size the code never reaches) | it passes whatever the code does | a test that fails when the rule it names is broken: try it once by breaking the code |
| a DESIGN.md written once and never updated | a reader believes it before the code | update it in the same change |

---

## 3. Choose the Right Access Operation by Structure

- **Sequence (Arrays / Lists / Blocks)**: Integer index $\rightarrow$ `b i block_get` (one spelling since v1.83).
- **Map**: key $\rightarrow$ `map_get` / `dict_get`.
- **Heap Pointer (from `hnew`)**: `hread` / `hwrite`. Never use `block_get` on heap pointers. Pointer arithmetic (`ptr 1 +`) is forbidden; compute integer offsets as Ints.
- **Numeric inner loops are kernels**: `a :left 0 :loff b :right 0 :roff n :count floats_dot`, `y :dst 0 :doff x :src 0 :soff n :count g :scale floats_axpy` (y += g*x), `floats_add`, `floats_mul`, `floats_scale`, `floats_sum`, `floats_max`, `floats_argmax`, `floats_from_bytes` (pixels to floats), `ints_sum`/`ints_max`/`ints_argmax`, and `bytes_be32`/`bytes_le32`/`bytes_be16`/`bytes_le16` for headers. They are written in C and run several times faster than the same loop in Scrooge (a QMNIST trainer went from 7,900 to 22,000 images/s). The `numeric` lexicon's `vec_*` words do the same on Ptr cells, slower.
- **Large numeric or byte data goes in compact arrays**: `n floats_new`, `n ints_new` and `n bytes_new` store 8, 8 and 1 bytes per element, where a Ptr's cells take 16 each, and the words check every index: `a i floats_get`, `a i x floats_set`, `a 0 :start n :count 0.0 :value floats_fill`, `src :src 0 :soff dst :dst 0 :doff n :count floats_move`, `a 0 n ints_sort`. Stream a file through `bytes_read ( fh array start count -- got )`. A record field may hold one (`grid Floats 1`).
- **Bulk heap work**: `hmove ( src soff dst doff count -- )` copies cells (overlap-safe), `hfill ( ptr start count value -- )` sets a range, `hsort` sorts one (numbers, or Blocks such as strings and rows, lexicographically; a cell holding a Ptr anywhere inside it, `hnull` included, stops the program, so a NULL marker in rows to be sorted must be a number or a Block). Use them instead of a per-cell loop.
- **An absent link**: `hnull` is a Ptr that refers to nothing (a tree's missing child, an empty list head). Test it with `p hnull =`; reading or writing through it is a fatal error.
- **Memory**: a Block owns the Blocks inside it and frees them with itself, and a heap cell owns what it holds, so nested data costs nothing once released. Bracket per-item work with `region [ ... ]` (an `hmark`/`hrelease` pair) so a long run does not keep every allocation alive. The checker rejects storing something made inside the region into a structure made before it (`RegionEscape`); copy results out as numbers or Blocks, or allocate the structure before the region. Since v1.98 the region itself may leave numbers and Blocks as its results: `db q region [ run_query ] -> [ ok err ]` needs no buffer to pass a flag out. A Vec, Dict, list or StrBuf made before the region may grow inside it (since v1.95 it keeps its slot when it grows), so a region around one record's or one query's work can still push its timing or its result row onto an outer Vec. A Ptr used after its region is a fatal error that names where it was made and released.
- **Codes get their own type**: a token kind, an opcode or a state is an `#enum`, not a number: `#enum Kw select from where union end` gives `Kw_select` .. `Kw_union` (0 .. 3), `Kw_count`, `Kw_name ( k:Kw -- s:Block )` for messages, and `Kw_of`/`Kw_raw` to convert from and to the number (an enum's `Kw_of` stops on a number that is not a code). Declare record fields and parameters as `Kw`, and the checker rejects comparing a code with a plain number (`t Tk_val Kw_union =`), arithmetic on a code, and a number passed where a code is expected; the SQL runs' worst bug (keyword 118 matching the literal 118) is then a compile error. `#type Name Base end` makes any Int, Float or Ptr its own type the same way (`#type Row Int end`, `Row_of`, `Row_raw`). Both cost nothing at run time. Library handles have types too: `map_make` gives an `IntMap`, so a word that takes a map declares `m:IntMap`, not `m:Ptr`.
- **Rows, keys and small results are `#struct` values**: `#struct Row name Block kind Shape age Int end` gives `Row_make` (label it: `"al" :name Shape_circle :kind 25 :age Row_make`), `r Row_age`, and `r 26 Row_with_age`, a new Row. Structs compare with `=` and sort field by field, so they serve as Dict keys, Vec elements and sort keys, and they never change under you. Use a `#record` only for state that changes in place.
- **Heap state with named fields**: declare it with `#record Name  field Type count init ...  end` (spec Sec.5) instead of hand-numbering offsets. Every field names its initial value (`0`, `nil`, `hnull`, `"root"`, an enum member, or a word such as `mkvec`), and `Name_new` stores it. A record is its own type (`b:Board` in signatures, a Ptr at run time). It generates `Name_new`, `Name_size` (so no field may be named size, new, of or raw), and per field a typed getter `Name_field`, a setter `Name_field_set` that takes the record first and the value last (`s i v`, or `s v` for a count-1 field), for a number field (Int, Float, Scalar) an adder `Name_field_add` that adds to it in place (`s i amount`, or `s amount`; since v1.97), and `Name_field_off`, the field's first cell, for bulk words such as `hmove`/`hfill`/`fread_into` that take a raw offset and the Ptr (`b Board_raw`): `#record Board cells Int 81 0 solved Int 1 0 end` then `Board_new -> [ b ] b 0 5 Board_cells_set b 1 Board_solved_set b 0 Board_cells print_int`.
- **File Handle (from `fopen`)**: `fgetc` / `fputc` / `fread` / `fwrite`, or the `file.sg` words below. A `File` is opaque in exactly the way a `Ptr` is: arithmetic on it, `hread`/`hwrite` through it, and `_at`/`_get`/`_set` into it are all static `TypeError`s.
- **Command-Line Argument (from `argv`)**: an ordinary `Block` of character codes -- index it, compare it, print it like any other string. `argc`/`argv` use C's indexing exactly: `0 argv` is the program, the first real argument is `1 argv`.

---

## 4. Block-Building Idioms

- **Sequential `cons` (Order-Preserving)**:
  Consing the values onto `nil` last one first (`nil v1 cons v0 cons`) gives them in order (`[v0, v1]`). Do NOT follow with `reverse`.
  ```scrooge
  { Preserves original order [10, 20] }
  nil 20 cons 10 cons
  ```

- **`fold` Accumulation (Inverting)**:
  Accumulating values during `nil blk [fold| ... | acc val cons ]` prepends elements one-by-one, which inherently reverses iteration order. Use a trailing `reverse` step when input order must be preserved:
  ```scrooge
  use "util"
  #copy_block ( blk:Block -- copy:Block )
    nil blk [fold| idx acc val _ | acc val cons ] reverse
  end
  ```

---

## 5. Numeric Conversions & Arithmetic

- **Two kinds of number (v1.89)**: `Int` (`3`, `-7`, `0xff`, `'a'`) and `Float` (`3.0`, `-0.5`, `314e-2`); a literal with a point or an exponent is a Float. Tag every number in a signature with its kind: indexes, counts, sizes and codes are `Int`, measurements are `Float`; a yes/no answer is a `Bool` (`true`, `false`, a comparison), not a number (since v2.33: `flag bool_to_int` is 1 or 0 where a count needs it). `Scalar` means either kind, for the rare word that takes both (`print_float`, a generic helper); a Scalar cannot be passed where an Int or a Float is asked for.
- **One kind per operation**: `+ - * / min max` and the comparisons take two numbers of one kind. An Int with a Float is a TypeError that says what to write: `x 2 *` for a Float x is `x 2.0 *`, `x 0 >` is `x 0.0 >`, and an Int n used with a Float is `n to_float`. `7 2 /` is the Int 3 and `7.0 2.0 /` the Float 3.5, so the kind of a division is always visible. `mod`, the bit words and every index, count and loop bound take Ints.
- **Values of unknown kind**: a heap cell (`hread`) or a Block element (`block_get`) can hold either kind, so the checker lets it through anywhere and the program checks it when it runs; give such values their kind as soon as you can (store numbers in a Floats or Ints array, or declare the word that reads them).
- **Float to integer**: `x to_int` truncates toward zero (`-3.9 to_int` is -3); `x floor` rounds down (`-3.9 floor` is -4), and "x 0.5 + floor" rounds to nearest. **Number to text**: `x 3 float_to_str` is the Block `"3.142"` for 3.14159 (exactly what `3 print_float` prints); `n int_to_str` (strings) for an integer. **Which kind of value**: `v type_of` is 0 for an integer, 1 a float, 2 a Block, 3 a Ptr.
- **Real functions and random numbers**: `exp`, `log` (natural), `sqrt` and `pow` ("2 10 pow" is 1024.0) return floats. `rand` gives a float in [0, 1), and `seed` ( s -- ) fixes the sequence; without a seed call every run gives the same numbers, so seed explicitly and record the seed when results must be reproducible. "rand n to_float * to_int" is an integer in 0..n-1.
- **Converting (`to_float`, `to_int`, `floor`)**: a mean of Ints is a Float, so convert both before dividing:
  ```scrooge
  #avg_calc ( total:Int count:Int -- avg:Float )
    total to_float count to_float /
  end
  ```

---

## 6. Standard Library Highlights

Import library lexicons at the top of the file via `use "<lexicon>"`.

- **Binary formats bit by bit (`bitread.sg`)**: a reader of a file or a Bytes, least significant bit first, the order of DEFLATE, gzip, zlib and PNG. `fh 65536 br_from_file -> [ br ]` (or `a start count br_from_bytes`); `br n br_get` reads n bits (0 to 32) as an Int, the first bit read the lowest; `br n br_peek` and `br n br_drop` for table decoding; `br br_align` skips to a byte boundary; `br dst off count br_bytes` copies whole bytes (a stored block, a trailer) and gives how many it got; `v n br_rev` reverses n bits (a Huffman code is packed from its top bit). Reading past the end gives 0 bits and sets `br br_over`, so check it once after a header or a block and report a truncated input yourself; `br br_at_end` says no bit is left and `br br_pos` how many bytes were consumed. Write a bit reader of your own only for another bit order.

- **Collections first (`vec.sg`, `dict.sg`)**: reach for these before writing a heap layout of your own. Both handles are types of their own (`v:Vec`, `d:Dict`), and every word takes the container first.
  - `Vec`, a growable vector: `8 vec_new -> [ v ]`, `v x vec_push`, `v i vec_get`, `v i x vec_set`, `v vec_len`, `v vec_pop`, `v vec_last`, `v vec_to_block`, `b vec_from_block`. An index outside the Vec stops the program, naming the word.
  - Sorting in your own order: write the order as a small word and pass it. `#by_age ( a:Person b:Person -- f:Int ) a Person_age b Person_age < end` then `v 'by_age vec_sort_by`, or `p 0 n 'by_age sort_by` for heap cells. The sort is stable, so to sort by two keys, sort by the second key first, then by the first. `v vec_sort` sorts in hsort's order (numbers, then strings and rows element by element).
  - `Dict`, a hash map from integer or string keys: `100 dict_new -> [ d ]`, `d k v dict_set`, `d k dict_get` (stops when absent), `d k dict_find -> [ v found ]`, `d k default dict_get_or`, `d k dict_has`, `d k dict_del`, `d k 1 dict_add` (counting), `d dict_keys`, or every slot with `d dict_cap [times| i | d i dict_slot -> [ k v live ] live if [ ... ] ]`.

- **Numeric kernels (`numeric.sg`)**: a vector is a Ptr, a start cell and a length, so one allocation holds a whole matrix (row r of a c-column matrix starts at `r c *`). `vec_dot ( a ao b bo n -- s )`, `vec_axpy ( y yo x xo n g -- )` (y += g*x, like `floats_axpy`), `vec_add`, `vec_scale`, `vec_sum`, `vec_max`, `vec_argmax`, and `vec_be32` / `vec_le32 ( p off -- n )` for a 32-bit integer in four byte cells after `fread_into` (binary headers).
- **Process figures (`procinfo.sg`)**: `proc_peak_kb ( -- kb )` is the peak resident memory (VmHWM) to report; `proc_rss_kb`, and `proc_status_kb ( key -- kb ok )` for any /proc/self/status field.

- **Signed Integer Formatting (`strings.sg`)**:
  `int_to_str ( n:Int -- str:Block )` converts positive and negative integers to digit character blocks (e.g., `-42` $\rightarrow$ `"-42"` prepended with ASCII `-` / 45).

- **Block Equality & Sorting (`util.sg`)**:
  - `#block_eq ( b1:Block b2:Block -- equal:Int )`: Checks length equality first, then folds element-by-element equality (returns `1` if equal, `0` otherwise).
  - `#block_sort ( blk:Block -- sorted:Block )`: Stable ascending sort, O(n log n) (it uses `hsort`). It sorts numbers, and Blocks lexicographically: a Block of strings sorts in byte order, a Block of rows column by column. For a descending order, `reverse` the result.

- **Safe Indexing (`array.sg`)**:
  - `#nth_or_default ( arr:Block idx:Int default:Unknown -- val:Unknown )`: Returns element at `idx` if within bounds (`0 <= idx < arr block_len`), otherwise returns `default`.

---

**Comparing and cleaning text (`strings`, since v2.21).** `line str_trim` drops spaces, tabs and line ends at both ends; `text "sel" str_starts_with` and `name ".sg" str_ends_with` give 1 or 0; `s str_to_lower`, `s str_to_upper`; `a b str_eq_nocase` (1 or 0) and `a b str_cmp_nocase` (-1, 0, 1, as `sort_cmp`) compare with case ignored, ASCII only. Use these rather than writing your own.

**Each lexicon's header and tests.** The comment at the top of `vec.sg`, `dict.sg` and `strings.sg` gives its purpose, layout, invariants and costs; `library/tests/vec_test.sg`, `library/tests/dict_test.sg` and `library/tests/strings_test.sg` show the words in use and run with `--test`.

**Building text.** Collect output in a string builder rather than consing a Block or printing piece by piece: `256 strbuf_new -> [ b ]`, then `b "x=" strbuf_add`, `b n strbuf_add_int`, `b x 2 strbuf_add_float`, `b 10 strbuf_add_char`, and `f_stdout b strbuf_write drop` or `b strbuf_to_str` at the end (`use "strings"`). `s 8 str_pad_left` and `str_pad_right` pad with spaces, `n int_to_hex` gives hex, `s 44 str_split` splits at commas, and `s 0 s block_len str_to_float` reads a decimal number. A read from standard input flushes standard output first (so a prompt shows), so a program that reads a line and prints a line in turn makes one write call per line: on large input, collect the output in a StrBuf and write it at the end, or read all of stdin first.

**Printing numbers.** `x 3 print_float` prints a number with 3 decimals. For times kept as integer nanoseconds, `ns 3 print_fixed` prints microseconds (`12345 3 print_fixed` is `12.345`), and `n 5 int_to_str_pad` zero-pads to 5 characters; both are in `strings.sg`. Do not hand-roll these.

## 6b. Sequential File I/O (`file.sg`)

A file is read and written as a Block of character codes -- the same representation `strings.sg` uses -- through an opaque `File` handle. Handles 0/1/2 are pre-opened as stdin/stdout/stderr, so the same words serve the standard streams (`f_stdin`, `f_stdout`, `f_stderr`).

**Reach for the whole-file words first.** They open, transfer and close in one step, and report every failure through an `ok` Bool:
```scrooge
use "file"
#save_report ( text:Block -- ok:Bool )
  "report.txt" text f_write_file
end
```
- `f_read_file ( path:Block -- str:Block ok:Bool )` / `f_write_file ( path:Block str:Block -- ok:Bool )` / `f_append_file ( path:Block str:Block -- ok:Bool )`.

**Open explicitly when one handle serves several operations.** Use the named mode helpers, never a bare mode integer:
- `f_open_read` / `f_open_write` / `f_open_append` `( path:Block -- fh:File ok:Bool )`, then `fclose ( fh:File -- ok:Bool )`.
- `f_read_all ( fh:File -- str:Block )`, `f_write_line ( fh:File str:Block -- ok:Bool )`. A line is `fh freadline` (a Block) or `fh a freadline_into` (into a Bytes, no Block per line); a string is written with `fh s fwrite`.

**Check the flag, always.** Nothing in this lexicon aborts on a missing file, a full handle table or a short write -- it returns `ok` false, `got` false, or a written count below `str block_len`. An `if` on that flag is not optional politeness; skipping it means using a handle that was never opened.

**Choose the granularity deliberately.** `freadline` reads a line in one C pass, and `freadline_into` reads it into a Bytes you reuse. `fh p start count fread_into` reads bytes straight into heap cells, with no Block per character, and `fh p start count fwrite_from` writes cells back as bytes in one call: stream a large file through fixed heap buffers that way (collect output in a buffer and write it when full, rather than one `fputc` per byte). `fread`/`fwrite` move a whole chunk as a Block. `fgetc`/`fputc` move one character and cost a word call plus a `cons` copy each, so use them only where the read must stop at some other delimiter. Never hand-write a per-character loop to do what `f_write_file`, `freadline` or `f_read_file` already does. `fseek`/`ftell` reposition a file (not a pipe).

**Mind the width.** One character read into a Block occupies a full Block slot, considerably wider than a byte. `f_read_all` is right for configuration and data files; stream anything much larger with `fread` a chunk at a time rather than accumulating the whole input.

---

## 6c. Command-Line Arguments (`args.sg`)

`argc` and `argv` use C's indexing exactly: `0 argv` is the program as invoked, the first real argument is `1 argv`, and `argc` counts both -- so `argc` is 1 for a program run with no arguments. An argument is a `Block` of character codes, so it prints and compares like any other string.

**Prefer `arg_or` over a bare `argv`.** It takes a default and returns just the argument, keeping the ok flag out of your call site:
```scrooge
use "args"
#output_path ( -- path:Block )
  1 "out.txt" arg_or
end
```

**Parse flags with `arg_flag`, `arg_value_or` and `arg_int_or`.** They cover the usual `-v`, `-f path` and `-n 1000` shapes without a hand-written loop; a missing, trailing or non-numeric value gives the default:
```scrooge
use "args"
#limit ( -- n:Int ) "-n" 1000000 arg_int_or end
#verbose ( -- f:Bool ) "-v" arg_flag end
#input_path ( -- p:Block ) "-f" "data.csv" arg_value_or end
```

**Iterate with `arg_tail`.** It gives the arguments *without* the program name, as a `Block` of `Block`s -- the shape a `[fold| ... ]` wants. It is also the only word here that materializes every argument, so ask for one argument by index when that is all you need.

**Scan flags with `arg_find`.** `"-v" arg_find` answers "was `-v` passed, and at which index", using the same found-flag convention as `find_sub`. The search starts at index 1, so the program name can never match.

**Distinguish absent from empty.** `argv` reports a missing index as `ok=0`, but an argument that was supplied and is empty (`prog ""`) is `ok=1` with an empty `Block`. Do not treat length 0 as "not given".

**Default paths under the home directory.** `"~/Data/x.csv" f_expand_home` (file.sg) gives the path the shell would; `"HOME" getenv` reads a variable directly. Never hard-code a user's home directory.

**Read `examples/args_demo.sg`** for the whole shape of a command-line program: flags separated from operands, the program named in a diagnostic, and standard input used when no operands were given.

---

## 6d. Your Own Modules

A program of more than a few hundred lines belongs in several files. Every file, the program's own included, `use`s the lexicons and modules it calls: a word of a lexicon or module that only another file uses is an UnknownWordError there, in the whole-program build too (since v2.13). `use "geo"` loads the file "geo.sg" from the directory of the file that says it (when no library lexicon is called `geo`), and a relative path works too, so a test in `t/` can say `use "../src/geo"`; a module is word definitions and its own `use` lines, with no top-level code (a ParseError since v2.13: the program's own file starts the run), modules may use each other, and each is loaded once. Errors, warnings, runtime word chains and `trace` name the module and its own line: `REJECT UnknownWordError geo.sg line 2 ...`. Give each module a test program that `use`s it. `-L DIR` names the library directory, not a directory of your modules: a program at the top that uses modules in `src/` says `use "src/geo"`.

---

## 7. Failure Checklist (Check Before Emitting Code)

**What is rejected most, measured** (rejections per run on the small-task suite, rounds 8 to 10, v2.15 to v2.17, 66 runs; check these first):

1. **ArityMismatch outside test words** (4 to 7 a run): an if whose branches leave different numbers of values, a call one argument short, a loop body that leaves a value behind, a frame that takes a value the body still needed. `--stack WORD FILE` shows where the depth first differs from what you meant (section 2b).
2. **ArityMismatch in a test word** (about 2 a run): the `and` missing after the second or a later check, so the test leaves two Bools. Every check but the first is followed by `and` (section 1).
3. **UnknownWordError** (1.4 to 2.7 a run): a word in a lexicon the file does not `use` (the message names it), a word not yet written, or a misspelling. Look a word up before using it.
4. **TypeError** (1 to 1.8 a run): an Int where a Float is asked for (`x 2 *` for a Float x; write `2.0`), or arguments in the wrong order. Label the arguments whose order is easy to get wrong (several of one type).

The list below covers the rules that cost fewer rebuilds, but are easy to miss.

1. **Reserved Words**: Never use reserved words as parameter names or frame aliases (`use`, `lexicon`, `and`, `or`, `not`, `bool_to_int`, `if`, `cond`, `else`, `map`, `fold`, `select`, `nil`, `cons`, `pair`, `end`, `dup`, `drop`, `swap`, `rot`, `over`, `block_len`, `seed`, `rand`, `exp`, `log`, `pow`, `sqrt`, `floor`, `abs`, `max`, `min`, `to_float`, `bitand`, `bitor`, `bitxor`, `bitshl`, `bitshr`, `bitnot`, `hnew`, `hread`, `hwrite`, `print_char`, `print_int`, `abort`, `hmark`, `hrelease`, `fopen`, `fclose`, `fgetc`, `fputc`, `fread`, `fwrite`, `argc`, `argv`, `clock_ns`, `block_slice`, `bitcount`, `bitctz`, `bitclz`, `hsort`, `print_float`, `getenv`, `freadline`, `fread_into`, `fseek`, `ftell`, `trace`, `hmove`, `hfill`, `exit`, `to_int`, `float_to_str`, `type_of`, `hnull`, `when`, `unless`, `and_then`, `or_else`, `sort_cmp`, `fwrite_from`, `fflush`, `to_str`, `bytes_new`, `bytes_len`, `bytes_get`, `bytes_set`, `bytes_fill`, `bytes_move`, `ints_new`, `ints_len`, `ints_get`, `ints_set`, `ints_fill`, `ints_move`, `floats_new`, `floats_len`, `floats_get`, `floats_set`, `floats_fill`, `floats_move`, `bytes_read`, `bytes_write`, `bytes_to_block`, `bytes_from_block`, `ints_sort`, `floats_sort`, `floats_dot`, `floats_axpy`, `floats_add`, `floats_mul`, `floats_scale`, `floats_sum`, `floats_max`, `floats_argmax`, `floats_from_bytes`, `ints_sum`, `ints_max`, `ints_argmax`, `bytes_be32`, `bytes_le32`, `bytes_be16`, `bytes_le16`, `until`, `while`, `region`, `str_to_float`, `freadline_into`, `hresize`, `bytes_resize`, `ints_resize`, `floats_resize`, `block_fnv`, `dict_probe`, `block_digits`, `block_rfind`, `call_place`). This is the list in spec Sec.10. Since v2.29 fourteen of them may name a value, the primitive then being out of reach in that word: `min` `max` `pair` `over` `exp` `log` `seed` `exit` `trace` `pow` `abs` `sqrt` `floor` `rand`.
2. **Lexicon Shadowing**: A `#word` named like a primitive is rejected. One named like a word of a lexicon the file uses is the program's own from v2.26 (`WARNING ShadowsLibrary` names the lexicon's word; that lexicon's own words still call theirs): delete it when the library's word does the job.
3. **Unbracketed `if` Condition**: Ensure the `if` condition is unbracketed expression (`flag if [ ... ] else [ ... ]`).
4. **Only Five Stack Shufflers**: `dup`, `drop`, `swap`, `rot`, `over`. There is no `pk`, `roll` or `nip`: each is an `UnknownWordError` (`pk` and `roll` are reserved for a possible future implementation). When a value is needed deeper than `over` reaches, bind it with a frame.
5. **Bracketed Values Are Data**: a `[ ... ]` used as a value may hold only literals (`[ 1 [ 2 3 ] ]`); build a Block from computed values with `cons` or `pair`. Cond branches, frame bodies and loop bodies are not values and nest freely.
6. **Correct Access Operator**: `block_get` for a Block, `hread` for a heap Ptr, a record's getters for a record, `fgetc`/`fread` for a file.
7. **Stack effects add up** (section 2b): every `if` branch has the same net effect, a second frame pops new values, and a count-1 record setter takes no index.
8. **Arithmetic edge cases**: integer `/` rounds down and `mod` is the matching remainder (the sign of the divisor), so `a = b*(a/b) + a\b` for every sign (`-7 2 /` is -4); integer overflow wraps; `<`/`>` compare numbers only; `a b sort_cmp` is -1, 0 or 1 for two strings (byte order) or rows. A `Ptr` used after the `hrelease` of its region stops the program with a message saying so.
9. **Do not name an alias after one of your words**: `-> [ tbl_name ]` would hide `#tbl_name` until the end of the block, so it is an error (`AliasShadowsWord`). Likewise `%` is not the remainder (use `mod`), and `&&`/`||` do not exist.
10. **Frame Scope Runs to the End of the Block**: in `-> [ x ] A B`, `B` still sees `x`. An if branch does not extend that way: an `else` written after a branch's `]` cannot reach an if inside it.

---

## 8. Checking, Building and Running

From the repository root:
```bash
compiler/scroogec_fast -L library --check-only prog.sg   # ACCEPT, or every error found
compiler/scroogec_fast -L library -o prog prog.sg         # optimised build (-O3)
compiler/scroogec_fast -L library --test src/stats.sg      # run the file's #test_ words (section 1); each result line shows as its test ends; a test still running after 60 s is stopped and named (--test-timeout N changes it)
compiler/scroogec_fast --words src/stats.sg                # every word, its lines, size in tokens and comment
compiler/scroogec_fast -L library --map prog.sg           # the files, the entry words, the words nothing reaches
compiler/scroogec_fast -L library --context st_var prog.sg   # one word for a change: its text, uses, the signatures it calls, its records, its tests
compiler/scroogec_fast -L library --callers st_var prog.sg   # every use of a word or type, in every module
compiler/scroogec_fast -L library --lookup vec_push        # a word's signature and description (add FILE for your own words)
compiler/scroogec_fast -L library --apropos hash string    # words whose name or description has every term
compiler/scroogec_fast --explain TypeError                 # an error class: the rule, a wrong and a corrected example
compiler/scroogec_fast -L library --stack st_var src/stats.sg   # the stack at the end of each line of one word
compiler/scroogec_fast --log build_log.tsv -L library -o prog prog.sg   # any command, plus one line in the log
compiler/scroogec_fast --init                               # AGENTS.md (the rules digest) and CLAUDE.md in the current directory
```

- A rejection states the rule of its class (`Rule (ArityMismatch): ...`); the third rejection of the same class in a row in the `--log` file also shows a wrong and a corrected example. `--brief` leaves both out, for a model that keeps the rules in its context. Until `--init` has written `AGENTS.md` here or above, a check or build ends with a note saying so.
- The compiler exits 0 on ACCEPT and 1 on REJECT, and a rejected build removes any older binary at the `-o` path, so `build && ./prog` never runs a stale program.
- Warnings go to stderr after `ACCEPT`; `--explain CLASS` gives each one's rule and a corrected example. `LargeWord` (a word doing more than one job, section 1), `SimilarWords` (words the same but for a call or two: one word with a word parameter), `ShortName` (a one-letter input of a word of three or more), `ArgumentOrder` (named arguments in another parameter's place), `AllocInLoop` (heap memory allocated on every trip of a loop and never freed: allocate once, or `region [ ]` per trip), `MutualRecursion` (words calling each other in tail position where one takes no inputs, so the cycle cannot run as a loop and stops at 65,536 trips), `UnusedWordTemplate` (a word with word parameters that nothing calls), `NotATest` (a `_test_...` word, which `--test` does not run: only `test_...` words are tests), `LikelySwapped` (a container and a value of unknown kind passed in each other's place), `UnusedName` (a frame none of whose names is read: a value left below it becomes the result; bind to `_` to drop on purpose), `EagerGuard` (`v vec_len 0 > v 0 vec_get ... and`: both sides run, so the read runs when the check fails; use `and_then [ ]`) and `ThreeWayLess` (a sort's `less` word ending in sort_cmp). Take them seriously. With more than 20 warnings, the style and speed classes (LargeWord, ShortName, SimilarWords, UnusedWordTemplate, AllocInLoop) are counted on one `WARNING summary` line and the others come in full; `--all-warnings` lists every one. A build of a file with no top-level code is refused (`NothingRuns`, an error since v2.04).
- `exit ( code -- )` ends a program with a status of your choosing.
- `--log FILE`, with any command, appends one tab-separated line to FILE (made with a header when missing): the time, the seconds the call took, the exit status, the verdict, the errors by class, the warnings, the arguments (without `-L` and `--log`) and the first error line (with the lines after it when it ends in a colon, as a refused `--edit`'s does). A wrapper script that passes it on every call keeps a record of a whole session.
- For a final speed measurement of a program that already runs correctly, `--no-ptr-check` leaves out the stale-Ptr check (about 7% in heap-read-heavy code). Develop and test with the check on.

**Find where the time goes with `--profile`**, not by guessing (a `--profile` build compiles every call as a real call, so small words show up in the table; the normal build compiles them in place, so a small word's time in the table includes a call the real program does not make: trust the counts, and time the normal build before and after a change): `compiler/scroogec_fast --profile -L library -o prog prog.sg` builds a program that prints, at exit, each word's calls, self time and total time to stderr, and the allocations made in each word (Blocks, heap cells, arrays) with the memory they asked for: memory that grows, or a word that copies far more often than you expect, shows there. Its own output is unchanged. Each timed call adds about 10 ns, so read the call counts as well as the times: a tiny word called 100 million times is the place to restructure.

## 8b. Editing Scrooge Source

The compiler edits source a whole word at a time, so you never need a script that searches for and replaces a snippet of text (which breaks on any difference in indentation). It finds definitions with the compiler's own rules, so `end` or `#name` inside a string or a `{ }` comment is never mistaken for code. Reading is `--words` and `--show`; every change to a word is one command, `--edit FILE`, where FILE is the file you are working on: a module you are building and testing on its own, or the main program (since v1.85). The everyday edit is one definition on stdin, which replaces the word of that name (or adds it if it is new):

```bash
compiler/scroogec_fast --words src/token.sg            # every definition: name, signature, lines
compiler/scroogec_fast --show tok_kind src/token.sg    # print one definition, with its comment
compiler/scroogec_fast -L library --edit src/token.sg <<'EOF'
#tok_kind ( ch:Int -- kind:TokKind ) ch is_digit if [ TokKind_num ] else [ TokKind_word ] end
EOF
compiler/scroogec_fast --fmt src/token.sg              # re-indent (two spaces per bracket level)
```

The definitions come on stdin, as the here-document above gives them; run with a terminal on stdin, `--edit` stops with a message instead of waiting (v1.95). The edit is checked: if FILE (with the modules it loads) compiled before and would not after, nothing is written and the errors are printed. Create a new file with your file tool; change the words in it with `--edit`. Several changes can go in one edit script, a list of steps applied in order to FILE and every module it loads:

```
{ checked: rows with fewer fields are skipped }
#parse_row ( line:Block -- row:Row ok:Bool ) ... end
#row_width ( r:Row -- n:Int ) ... end
rename parse_row read_row
delete old_reader
move read_row rows.sg
into rows.sg
#row_valid ( r:Row -- f:Int ) ... end
```

- A definition (`#name ... end`, with the comment above it if any, and a section header above that with a blank line between, since v2.25; a header the file has already is not added twice) replaces the word of that name wherever it is, or is added after the last definition of FILE (so top-level code at the end stays last), or of the file named by the last `into FILE`. A private word (`_name`) is replaced only in that file: another module's `_name` is a different word, so put `into ITS_FILE` first to change it. A test (`test_name`) is treated the same way since v2.10: each module may have its own test of a name. `--edit` does not reorder a file: to place a new word elsewhere, `move` it to a module, or reorder with the file tool. A definition whose old text has no `end` (so the file does not parse) replaces it up to the next definition (since v2.11; it was added as a second copy). A script that defines a word and later deletes it is refused (since v2.11; the word was lost). In a file with no definition left, a new word goes above the top-level code.
- A definition replaces the word of that name on its own: give the new definition, with no `delete` of the old one (a `delete NAME` in the same script as a new `#NAME` is refused, since the word would be gone).
- `delete NAME` removes a word and its comment; after `into FILE`, the one in that file (since v2.11, for a name defined in two files). `rename OLD NEW` renames the definition, every call and every `'OLD` reference in the program and its modules, but not strings or comments; a private `_word` only in its own module. It refuses a NEW that is already defined or reserved, and an OLD that is also a local name somewhere (give the definition that binds the local again, with the local renamed, as a step before the rename). Run on a module, it refuses while a file beside it uses the module and calls OLD, since that call would keep the old name: run it on the program, which renames those calls too (since v2.09). `move NAME MODULE` moves a word to the module next to FILE, adds the `use` lines it needs there and `use "FILE"` where it is still called; it refuses while the word calls words that stay behind, so move those first (in the same script).
- `after NAME` (since v2.20): the new definitions that follow go after #NAME, in its file, in the script's order (`after parse_term`, then `#parse_factor ...`), instead of after the file's last definition. `head`, then comment lines: they replace the file's leading comment (its purpose, layout and invariants), and nothing else.
- `use "NAME"` on a line of its own adds that use line to FILE (or to the `into` file), below its last use line (or its leading comment when it has none) and above the comment of its first word, unless the file has that use line already (since v2.07; before, it was dropped; since v2.14 a string `"NAME"` elsewhere in the file no longer counts as the use line).
- A step line starts at column 0; everything else is definition text, checked before anything is written (balanced brackets, every definition ended, the parser accepts it). Text outside every definition that is not a step (a misspelled `renam`, a `replace #w` line) is refused and named (since v2.09; it was dropped). Two edits of files in one directory run one after the other (since v2.09; at the same time, one could undo the other).
- A word's comment is the run of comment lines directly above its `#name` line, with no blank line between: `--show` prints it, `delete` removes it, and a replacement replaces it when the new text brings its own, and keeps it otherwise. In a script, a comment with a blank line between it and the next definition, or before a step, is refused (since v2.10; it was dropped).
- **The whole script is one checked edit.** The compiler writes the files, checks FILE, and if FILE was accepted before and would now be rejected, it restores every file and prints the errors, so a bad edit never reaches the disk. `--no-check` skips the check. The message lists the steps and ends with `checked: src/token.sg: ACCEPT`. When FILE was rejected before the edit and still is after it, the edit is written, the errors that remain are printed, and the exit status is 1, so one call shows what is left to fix.
- To change a few lines inside a long word, `--show` it, edit the text, and give it back to `--edit FILE` on stdin.
- `--fmt` changes only leading whitespace, never the code or the line count, and `--fmt --check` reports whether a file is already formatted.

## 8c. Changing a Program You Did Not Write

When you take over a program (another agent's, or your own after a reset of your context), find your way in it before changing anything, and change it in small checked steps.

1. **Run its tests first**: `--test --deep MAIN`. What passes now is what you must keep passing; a test that already fails is not yours to explain away later.
2. **Read the shape, then the words.** `--map MAIN` lists the program's files with their uses and records, its entry words, and the words nothing reaches (dead code to delete, or to leave alone); `--words FILE` lists every definition with its signature, size and the first line of its comment; the top word (`main`, or the word the program's last line calls) reads like the outline. Read the records and enums next: they say what the program keeps. DESIGN.md says what was intended; where it disagrees with the code, the code is what runs, and DESIGN.md is what you fix.
3. **Find every use before changing a word.** `--context NAME MAIN` gives in one call the word's text, its uses, the signature of each word it calls, the records and enums it uses and the tests that call it: start there, instead of a `--show`, a `--callers` and several `--lookup`. `--callers NAME MAIN` lists its calls, its `'NAME` references and, for a record or type, every signature that names it, across the modules, with the word each is in; a changed signature must fit all of them (the checker will say which do not).
4. **Write the test for the change first**, and see it fail: then you know it tests the change.
5. **Change through `--edit`** (section 8b), one word or a few at a time: the edit is checked with the files beside it (or one folder up) that load the file, and nothing is written if one of them would no longer compile: deleting a word another module calls is refused, with the caller named. When the program is rejected already, an edit is written only if no more words get errors; to change a word and its callers, give them all in one edit script.
6. **Run the tests again,** all of them, then the program on its real input.
7. **Leave it as you would want to find it:** delete what your change made unused, keep the kinds an enum, and update DESIGN.md if a module, record or enum changed.

---

## 9. Debugging a Program That Runs Wrong

Work from cheapest to most detailed, and stay in Scrooge:

1. **`assert` your invariants** (`use "util"`): `count 81 <= "count past the grid" assert` stops the program with that message the first time the invariant fails, instead of minutes later with a corrupted result.
2. **Read the word chain.** A runtime `Fatal:` error, and an `ABORT:` from a word (a library word's check included), is followed by the words that were running, innermost first, each with its definition line (`in #report (defined line 2)`); start there. An optimised build leaves out small words; **build with `-O0` and run again** for every word and the line each was called from (`in #third (defined line 2), called from prog.sg line 3 (in #middle)`), headed by the line that failed (`at prog.sg line 7 (in #peek)`; for a library word's check, its line in the lexicon). `--test` builds that way, and a failed check prints its own place (`t.sg line 4 (in #test_up): a goes up: got 129, want 65`).
3. **`to_str` any value** for a message or a test: `x to_str str_print` writes numbers, floats (`3.0`), nested Blocks and strings (`[ 104 105 ] { "hi" }`) whole, as Scrooge text.
4. **`trace` a value**: `x trace` prints `trace line N: <value>` to stderr, for any type: numbers, Blocks (the first 64 elements, and as text when they are all printable characters), and a Ptr as its size. It consumes the value, so trace a frame-bound name (`-> [ x ] x trace ... x ...`) or a `dup`. stdout is flushed first, so traces appear in order with the program's output.
5. **Make the program observable**: a debugging flag that prints intermediate results (a parsed structure, a row count per step) finds most logic errors faster than any tool.
6. **Shrink the input.** When a large input fails, find the smallest input that still fails (halve it until it passes), and turn it into a test.
7. **`--debug-stack`** prints whatever the program left on the stack at exit, and **`--profile`** shows which words run how often: a count far from what you expect is a bug, not just a hot spot.

## 10. Long-Running Programs

A program that runs for minutes can also run away: an unbounded join, a leak, a loop that never ends.

- **Cap its memory** when you run it: `(ulimit -v 4000000; ./prog ...)` stops it at about 4 GB instead of letting it exhaust the machine.
- **Start small**: run on the first few inputs (a `-n` flag) before the whole data set, and scale up only when the small run is correct and its time and memory look proportionate.
- **Make it report progress** (a line every N items) so a stalled or slowing run is visible: write it to stderr (`f_stderr`, unbuffered), or to stdout followed by `f_stdout fflush drop`, since redirected stdout is buffered and would show nothing until the buffer fills.
- **Measure memory as resident memory**: `VmHWM` in `/proc/self/status` (`proc_peak_kb` in the procinfo lexicon), or the maximum resident set size from `/usr/bin/time -v`. `VmPeak` counts reserved address space too (every program reserves a 1 GB stack it mostly never touches), so it overstates by about 1 GB.
- **Watch it and stop it early**: if memory keeps growing, progress stops, or the output is already wrong, kill it and fix the cause rather than waiting for it to finish.

Speed and size in numeric code:

- **Every heap cell takes 16 bytes**, whatever it holds (a byte, an integer, a float). A million-byte file read into cells takes 16 MB; when that matters, pack several small values into one integer cell with `bitshl`/`bitor` and take them apart with `bitshr`/`bitand`, inside a pair of named words that pack and unpack them, so no other word sees the layout (section 2f).
- **Name the operands of a non-commutative update.** In a line with more than two intermediate values, a `-` or `/` applied in the wrong order is accepted and runs (`lr v * w -` is lr*v - w, not w - lr*v): bind the values with a frame first (`-> [ w g ] w lr g * -`), and test a numeric kernel on inputs whose answer you know, or against a second, simpler implementation of the same computation.
- **A counted loop keeps fast heap access when its body calls only small words.** A `[times| ]` or `[for| ]` loop whose body calls no word, or only small non-recursive words (they are compiled in place, section 1), and no `hrelease`, checks each heap address once, before the loop; each `hread`/`hwrite` through a variable from outside the loop then costs one bounds check (measured on three numeric programs: 20-35% faster than when every access re-checked its address). A call to a recursive or large word in the body turns this off for that loop; build with `--loops` to see, for every counted loop, whether it has fast access and, if not, which call prevents it. So split a loop body into small words freely.
- **A value read once and reused in a hot loop is faster after `to_float`** (or `to_int`, for an integer): `c 0 hread to_float -> [ g ]` before a loop that multiplies by `g` on every iteration. The generated code then knows g's kind and drops the checks it would otherwise repeat each time round (measured: a multiply-add loop 30% faster). Values read inside the loop gain little from it.
