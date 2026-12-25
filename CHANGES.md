# Scrooge: what changed in each release

Newest first. The README says where to start; this file is the history.

## What changed in v2.38

- **A missing `]` is reported at its `[`.** Without its `]`, a word's body was read on through every later definition, the library's included, and the rejections named library words (`REJECT ParseError vec.sg line 97: #_sort_left takes word parameters ...`). One SQL benchmark run spent 581 rejected test compiles finding one missing bracket. Now the word ends where the next definition starts, and there is one error: `line 3 col 27: unterminated [ block (the `[` here has no `]`)`, with the module's file name when it is in a module. v2.34 fixed the same for a stray `]`.
- **`--context NAME MAIN`: one word, ready to change.** One call prints its definition and comment, its uses outside the tests, the signature, place and first comment line of each word it calls, the records and enums it uses, and the tests that call it. It replaces a `--show`, a `--callers` and several `--lookup` calls; in earlier maintenance runs a third to a half of the compiler calls were such lookups. Long lists are cut, with the count and the command for the rest. On two SQL engines (791 words) the median output is under 2,000 characters and the longest 8,700. Whether it saves an agent tokens is not measured yet.

## What changed in v2.37

From an A/B test of the SQL benchmark on three models (agy, Opus, Qwen: the current rules against labels optional and no word-size limit).
- **Labels are optional by default.** A call of 4 or more inputs no longer has to label every argument; a label you write is still checked, and `--labels-required N` brings back the old rule. With labels optional and no size limit, agy used 41% fewer tokens (12.9M against 21.8M over 3 and 5 runs) and 40% fewer compiler calls; Opus used about the same tokens (32.6M against 34.4M) with a third fewer calls and rejections; Qwen stayed within its wide spread. No argument passed in the wrong order reached a test in any of the 7 runs: the ones the agents wrote were TypeErrors.
- **`LargeWord` is a hint, not a limit.** The warning still marks a word over 60 tokens or 3 levels of nesting; the docs now say to split a word where it does two jobs or where that makes it clearer, not to meet a size.
- **Tool modes work after other options.** `--lookup`, `--apropos`, `--explain`, `--show`, `--words` and `--edit` ran only as the first argument (after `-L` and `--log`): after `--labels-required 0` a lookup said "file not found" and `--edit` printed ACCEPT and wrote nothing. The label options are now taken wherever they are written (and an `--edit`'s check keeps them), and a tool mode after another option is an error that says so.
- **RegionEscape follows the words a region calls.** A word called inside `region [ ]` that always stores a value it allocates into something made before the region (a cache field of a record, say) is rejected at the call, with the chain of calls that does it. Before, the program built, and the next read of that value stopped it ("hread through a Ptr ... released by hrelease"), as one of the A/B engines did. A store on some paths only is left to that run-time check.

## What changed in v2.36

Four compiler messages, the ones that took an agent the most compiles to act on. They were found by giving the model a compile tool, as an agent has (Qwen, thinking on, 14 tasks x 6 programs: 82 of 84 pass with the tool against 45 without it), and reading every rejection it got.
- **A closing `if`** (`flag if [ t ] else [ f ] if`, as `fi` or `end if`) is named: "this `if` closes nothing ... Delete this `if`". Before, the message spoke of Factor's order, and 7 of 8 such programs were never fixed.
- **A body that begins as if its inputs were still on the stack** (`#show ( numbers:Block -- ) block_len ...`) is told that a word's inputs are taken into their names at entry: `numbers block_len`.
- **Arguments in another order** are named as written and as wanted when that is unambiguous, also when one value's kind is unknown: `v p i hwrite` gives "as if written `value ptr index hwrite`; `hwrite` takes ptr first: `ptr index value hwrite`".
- **The `ok` flag of `str_to_int`** (and any word that leaves a flag on top of its value) **used as the number** names the word and `str_to_int -> [ value ok ]`, where the message offered `bool_to_int`, which builds and prints the wrong number.

Measured on a rerun of the same probe: every case where one of these messages fired was fixed (before: 12 of 21 never were); checks per program 2.85 to 2.58.

## What changed in v2.35

- **`find` over a Block's elements: `blk [find| i v | c ]`.** v is element i; the result is the first i whose c is true, or -1, as with `n [find| i | c ]` (unchanged). In probe 7 with thinking on (Qwen, 8 programs per card) the first-negative task passed 8 of 8 with it and 3 of 8 without, where programs wrote a header with two names that the compiler rejected. An Int, a Vec or a compact array before `[find| i v |` gets a message naming its own form.
- **The card says what it used to leave out.** With thinking on, most failures were not rejections but answers that never came: the model wrote a draft early and spent the rest of its 24k-token budget re-checking facts the card did not state (what `dict_set` or `str_print` leave, whether `[ 5 -2 9 3 ]` is a data Block, whether Unknown fits an Int parameter). A paragraph now states them, with the advice to write the program and let the compiler check it, and the card has a row for `block_len` and `block_get`. On the 14 tasks that ran out of budget (6 programs each): 26 of 84 passed with the Block rows alone, 45 of 84 with the paragraph. Against the v2.34 card on the 20 probe tasks (6 programs each, thinking on): 87 of 120 against 75, budget run-outs 28 against 38.
- **Measured and not adopted:** labeling every argument that could trade places with another (first-try passes 43 to 22 of 64, no silent swap to prevent) and `;` as the definition terminator (18 to 14 of 48).

## What changed in v2.34

- **One branch word: `flag if [ t ] else [ e ]`** (breaking). The `else` is optional, and `flag not if [ b ]` runs b when flag is false. `cond`, `when` and `unless` are unknown words whose message names `if` (`--legacy-order` keeps them). In probe 6 (Qwen, 160 programs per card), the card with `cond`, `when` and `unless` drew `when` in 52 programs and `cond` in 6, and then the `else` that `when` does not take: 18 branch parse errors. With `if` alone: 1 to 2. A program moves over mechanically: `cond [` and `when [` become `if [`, and `unless [` becomes `not if [`.
- **Factor's order is named.** `flag [ t ] [ f ] if` (5 of 160 programs in the v2.34 card probe) gets a message that says the branches come after `if`: `flag if [ t ] else [ f ]`.
- **A stray `]` is reported where it is.** In a program of several modules, an extra `]` in one word made the checker read that word's body on through every later definition, the library's included, and the rejections named library words (`REJECT ParseError vec.sg line 138: #_sortc_left takes word parameters ...`) instead of the `]`. In the v2.33 small round one agent spent 89 rejections on it and rewrote working code around `sort_by_ctx`. Now the `]` is the error.
- **Docs: one line, one step.** The cheat sheet and the digest (`--init`) teach a line discipline: in a word body, end each line that leaves values for a later line by binding them with `-> [ names ]`. In probe 4 (Qwen, 6 stack-heavy tasks x 8 samples) it doubled the bindings per program and halved first-try ArityMismatch (10 to 5); 34/48 passed after repairs against 32/48 without it. Stack checkpoints, tried in the same probe, do not ship: written with names they became a false friend (1/48 first try), and written as types only they did not help (26/48 against 28/48).

## What changed in v2.33

Two breaking changes, from the false-friend audit and its probes (NEXT_RELEASES_PLAN.md). Old programs are rejected with a message that names the new form.

- **Bool.** A flag is a type of its own: `true` and `false`, the result of `= != < > <= >=` and of `and` `or` `not`, and what `cond`, `when`, `unless`, `and_then`, `or_else`, `find`, `until`, `while` and `select` take. A Bool is not a number and a number is not a Bool: `flag bool_to_int` is 1 or 0 (to count it or store it), an Int becomes a Bool by a comparison (`n 0 !=`; `n not` is now `n 0 =`), and `=` between a Bool and a number is a TypeError (`flag 1 =` is `flag`). A test is `#test_x ( -- ok:Bool )`. Library words that answer yes or no return a Bool (`expect_eq`, `str_to_int`'s ok, `find_sub`'s found, `dict_has`, `is_digit`, the file words' ok, `freadline`'s got, `fopen`'s ok, ...), and a sort's order word is `Word(a,b--Bool)`, so a -1/0/1 comparison is a TypeError before it runs. At run time a Bool is 1 or 0: nothing is slower.
- **The remainder is `mod`** (`-7 2 mod` is 1, floored as `/` is). `\` is an unknown word whose message names `mod`. In the probe (Qwen, 48 programs per spelling) the remainder was misspelled `%` or `mod` in 25 programs with `\` and in none with `mod`.
- **Faster programs on average.** Generated programs are compiled with `-falign-loops=32` as well as `-O3`. On the perf set: qmnist_agy1 -23%, qmnist_crush3 +10%, the others within 2%; the sum is 13% lower. Without it, the Bool migration of sql_crush4 ran 31% slower: one removed comparison changed gcc's code layout. The same C ran as fast as v2.32's under every other flag set tried.
- **Tests and checks.** A `cond` whose branches leave a Bool and a number in the same place is a TypeError.

## What changed in v2.32

From an audit of where agents were misled by habits from other languages (5,772 rejections and 253 friction logs): a difference the compiler names costs about one attempt, one it does not costs from half an hour to two hours. This release removes the silent ones it can.

- **String escapes are those of a character literal, and no others:** `\n` `\t` `\r` `\0` `\\` `\"`. Any other, such as `"\d"` or `"\x7f"`, is a ParseError naming its line and column (it was silently the letter: `"\d"` was `d`). `"\0"` is the code 0, as `'\0'` is (it was the character `0`).
- **A sort order word must leave 1 or 0:** `sort_by`, `vec_sort_by` and the `_ctx` forms stop the program, with a message naming `sort_cmp 0 <`, when the word leaves another value. A -1/0/1 comparison used to sort in a wrong order without a word.
- **Messages:** `<>` names `!=`; `&&`, `||` and `!` name `and_then` and `or_else` for a short-circuit.

## What changed in v2.31

From the v2.30 retest and an A/B round on v2.30 with and without `AGENTS.md`: the digest did not change the rejection rate, but runs with it wrote more helpers of four or more inputs and were rejected more often for unlabelled arguments in their calls; and a test that began with a comment could not be a stop test.

- **Comments may come before `"msg" expect_stop`:** a test word that starts with a `{ comment }` and then `"msg" expect_stop` now runs alone as a stop test (it was refused as misplaced). `expect_stop` after code is still refused.
- **The digest on labels:** a computed argument takes its label after the computation (`0 1 + :start`), with a checked example; and a helper of four or more inputs needs every argument labelled at each call unless the caller's names equal its parameters', so give it fewer inputs or name the values alike.

## What changed in v2.30

From the v2.29 retest: the rules agents wrote into `AGENTS.md` were now right, but did not lower their rejection rate (runs with and without notes were rejected at the same rate), and the same facts were rediscovered run after run (loops in 33 of 39 runs' notes, frames in 30, tests in 28), each costing rejections first.

- **The digest carries the rules agents kept writing down:** loops leave their carried values, `[find|`, a frame takes its values off the stack, a field word consumes its record, labels (which arguments need one; a label never moves a value), `and`/`or` take both sides, `\` is the remainder, fixed-length zeroed arrays, which names a value may take, and how `#test_` checks combine. Each example in it is built and run by the compiler's tests and prints what the digest says. Rule 6 no longer says every argument needs a label: only one whose type another parameter shares.
- **`This project` replaces `My notes`:** the agent's section is for the project's own state, which a compaction loses too: build and run commands, the command line the program must accept and how it will be called, the files, what is done and what is next. A language rule goes there only when a probe shows the digest or the documentation wrong.
- **`--init` updates an older digest:** in an `AGENTS.md` with an earlier version's rules, they are replaced by this version's; the agent's own section and anything around the digest are kept.
- The cheat sheet lists `\r` among the string escapes.

## What changed in v2.29

From the v2.28 retest: agents wrote their own rules into `AGENTS.md` (17 of 18 small runs), and some of those rules were wrong; and names like `min`, `pair` and `over` kept being refused as parameter names.

- **Fourteen reserved names may name a value:** `min` `max` `pair` `over` `exp` `log` `seed` `exit` `trace` `pow` `abs` `sqrt` `floor` `rand` can be an input, a result, a frame name or a loop's names (`#clamp ( value:Int min:Int max:Int -- v:Int )`). In that scope the name is the value and the primitive is out of reach; a body that meant the primitive gets an ArityMismatch that says so. No word may be named like one, and the other reserved words (`end`, `map`, `cond` ...) stay reserved.
- **`My notes` in the digest asks for a probe:** add a rule only after a small program you ran shows it, and write it with the probe's code and output. A rule guessed from a rejection may be wrong, and the file is read at every request.

## What changed in v2.28

From the v2.27 retest's session logs: the two Qwen regex runs read the documentation once, in their first 4 minutes, then had their context compacted every 2 hours or so and never read it again; across about 1,900 rejections they ran `--explain` 4 times.

- **`scroogec_fast --init`** writes `AGENTS.md` in the project directory: the ten rules most often broken, with examples, and a `My notes` section for the agent's own. Coding agents (opencode, Codex and others) send that file with every request and keep it after a compaction. It also writes `CLAUDE.md` with `@AGENTS.md`, since Claude Code reads only `CLAUDE.md` when there is one. An existing file is never replaced: the digest or the import line is added to it. Until it has run, a check or build ends with a one-line note saying so. The README's first step is now `--init`.
- **A rejection states its rule**: `Rule (ArityMismatch): ...`, the rule `--explain` gives, after the message. The third rejection of the same class in a row in the `--log` file (the benchmarks' `sgc` writes one) also shows a wrong and a corrected example and says to read the cheat sheet again. `--brief` gives the old form, for a model that keeps the rules in its context.
- **A module named like a library lexicon takes the lexicon's place**, with `WARNING ModuleShadowsLexicon`, instead of being refused: `use "stats"` beside a `stats.sg` loads the module. The program then sees none of that lexicon's words; a call to one says the module took its place. `--test --deep` and `--edit` with `move` treat the file as a module.

## What changed in v2.27

From the v2.26 retest (three regex runs and a small-task round: every round-12 program used the new library words, and its own versions of them fell from 67 to 17) and the second half of the library plan.

- **New lexicons,** named so that no module in the benchmark corpus has their names (a module named like a lexicon the program uses is refused: 19 programs have a `stats.sg`, 9 a `heap.sg`). `heapq`: a min-heap of Int (`heap_new`, `heap_push`, `heap_pop`, `heap_peek`, `heap_len`) and a priority queue (`pq_push ( pq priority value )`, `pq_pop` gives priority and value; equal priorities come out in push order). `percentiles`: `ints_mean`, `ints_median`, `ints_percentile ( array start count pct )` (nearest rank) and `ints_percentile_sorted` over an Ints range. `digest`: `md5_str_hex`, `md5_hex`, `crc32`, `adler32`, `fnv1a` over a Bytes range, and `crc32_new`/`crc32_add`, `md5_new`/`md5_add` to feed them in pieces; checked against Python's hashlib and zlib. `bits32`: `u32`, `add32`, `mul32`, `not32`, `rotl32`, `rotr32`.
- **More words in existing lexicons.** `bytes_put_le16`, `bytes_put_be16`, `bytes_put_le32`, `bytes_put_be32` write what the `bytes_le16` .. `bytes_be32` primitives read. `strbuf_add_bytes` and `strbuf_bytes` make StrBuf a growable byte buffer (80 programs wrote their own).
- **The skill guide's "before you write one" table** lists the new words, and a word of yours named like one (`sift_up`, `md5`, `rotl`, `crc_update`, `percentile`, `put_le32` ...) draws `WARNING LibraryWord` naming it; `--lookup` of those names gives the library word.
- **Only the library words a program reaches are compiled.** Library words nothing in the program calls used to be compiled too: the C is smaller (30% for a QMNIST program), and adding words to the library no longer moves a program's code. (It does not undo v2.26's 10% on that QMNIST program: its speed depends on where gcc places its loops.)
- **An input or result named `exp`** (e to a power) is refused with `expected` or `want` suggested; `exit` and `log` get suggestions too (the retest: `exp` meaning "expected" in three runs).
- The SQL benchmark prompt says the MD5 must be the program's own (not the `digest` lexicon), so new SQL runs stay comparable with the old ones and with Go.

## What changed in v2.26

From the v2.25 measurement (a regex engine written from scratch and a speed task on the SQL engines, each by Qwen and by agy, in Scrooge and in Go: all fourteen runs correct, the Scrooge regex runs at 2 to 2.8 times the Go time) and the library plan (the words 162 programs wrote for themselves).

- **`--edit` no longer destroys a file through `into`.** `--edit src/run.sg` with `into src/top.sg`, where top.sg exists but run.sg does not load it, took top.sg for a new file and replaced its whole content with the new definitions, saying "added" (a regex run lost its runner this way). Such an `into` is refused, the file untouched, and the message says to edit through the main file.
- **A program word may have the name of a library word.** A `#word` named like a word of a lexicon the file uses was a `DuplicateWordError`; it is now the program's own, with `WARNING ShadowsLibrary` naming the lexicon's word, and that lexicon's own words still call theirs. So a library word can be added without breaking a program that wrote its own (adding `die` would have broken 29 of the 162). A template (a word with word parameters) and a lexicon type's `T_of`/`T_raw` still cannot be redefined.
- **Library: the helpers programs kept writing.**
  - New lexicon **`bytes`**: `bytes_find` (memchr), `bytes_count`, `bytes_line_end`, `bytes_skip_space`, `bytes_scan_int` (an integer where it stands: value, next, ok), `bytes_to_int`, `bytes_cmp`, `bytes_eq_block`.
  - **`file`**: `f_read_bytes ( path -- data count ok )` and `f_read_all_bytes ( fh -- data count )` read a whole file or standard input into Bytes (an 81 MB file: 0.06 s and 150 MB, where `f_read_file` took 26.5 s and 3.4 GB); `f_fail ( message -- )` writes the line to stderr and exits with status 1.
  - **`strings`**: `is_alpha`, `is_alnum`, `is_ident_start`, `is_ident_char`, `is_print`, `is_hex_digit`, `hex_value`, `hex_digit`; `is_space` now includes 11 and 12 (vertical tab, form feed); `strbuf_add_int` writes its digits into the buffer instead of building a Block a digit at a time (2.3 times as fast).
  - **`math`**: `div_trunc` and `mod_trunc`, division toward zero as C and SQL do it (`/` and `\` floor).
  - Tests for each in `library/tests/` (`bytes_test`, `file_test`, `math_test`, and more in `strings_test`).
- **Finding them.** `--lookup` and `--apropos` answer the names other languages use (`read_stdin`, `slurp`, `die`, `memchr`, `memcmp`, `atoi`, `trunc_div`, `hex_val`, `is_name_char` ...) with the library word. A program word so named, whose results match the library word's, draws `WARNING LibraryWord` naming it (counted with the style warnings). The skill guide's "Which Words for Which Job" table lists the new words; the wordfreq and wavstat examples stop through `f_fail`.
- **A loop word's call to itself needs no labels**: the call that steps a recursive word with 4 or more inputs passes its own state in its own order, so `ArgumentLabel` no longer asks for labels there (a regex run had 43 such rejections).
- **`--edit` replaces `'{'`, `'}'` and `'"'` by their codes** (123, 125, 34) in the files it edits, with a note, instead of refusing every edit of a file that had one.
- **Messages**: an `#enum` member named `of`, `raw`, `count` or `name` gets a rename suggestion; a record input given a Ptr names `hnull Node_of` for the absent record.
- **Measured, not changed**: inlining larger words (the limit at 120 and 200 instead of 60) gave no speed on six v2.25 programs and made their C 30 to 50% larger.
- **Verified**: every gate, gate R108 for the above, and the release check.

- Speed: one perf-set program (qmnist_agy1) runs 10% slower than on v2.25 with the same generated code; adding unused words to strings.sg moves its hot loops. No gcc alignment flag fixed it without slowing another program by 12% or more, so v2.26 keeps `-O3`.

## What changed in v2.25

From maintenance at scale on v2.24: twelve changes (LIKE, UPDATE and DELETE, LIMIT and OFFSET) made by an agent to four SQL engines that it did not write, two in Go and two in Scrooge. All twelve were correct; the Scrooge runs took 1.77 times the Go runs' time.

- **A record field of a record type declared later in the file starts from `hnull`.** `limit Node 1 hnull` in a record above `#record Node` was a TypeError in `#Select_new` ("expects Node but got Ptr") whenever `Node` had a field made by a word, though the rule allows it. Two of the six Scrooge runs hit it; the engine's author had worked around it with words like `mk_none_term`.
- **`--edit` keeps a section header.** A comment with a blank line between it and the next definition (`{ ---- UPDATE and DELETE ---- }`) was refused; it now goes in above that definition, blank line kept, and a header the file already has is not added twice. A comment after the last definition is still refused.
- **`--edit` names a missing `#`**: `inc ( x:Int -- y:Int ) ...` gets "lacks the `#` of a definition: write `#inc ( ...`".
- **`--callers` on a name the program lacks** gives the program's names spelled nearly so (`eval_colum`: `eval_column`), or those with its prefix (`Stmt_source`: `Stmt_cols, Stmt_kind, Stmt_rows, ...`), where it pointed to the library.
- **Verified**: every gate, gates R106 and R107 for the above, and the release check (no verdict, code or output change in the corpus).

## What changed in v2.24

From the v2.22 measurement (two SQL builds, nine maintenance runs, small-task round 11) and a SQL build by a larger model (agy).

- **`--edit` no longer refuses the fix of a reserved name or a duplicate word.** Those errors stop the checker, so the edit that fixes one shows the errors they hid, and v2.18's rule counted those as the edit's own. In round 11 one run spent 22 calls on it, and 10 of the SQL runs' 14 refused edits were this case. The edit is now written and the errors that remain are listed.
- **A fault names the line that failed.** In an `-O0` build (and so under `--test`), the chain after a `Fatal:` or an `ABORT:` begins with the line that failed inside the innermost word (`at prog.sg line 7 (in #peek)`); before, it gave only the line each word was called from.
- **A reserved name gets a suggestion**: `end` as a result or frame name (11 times in round 11) gets "for example `stop`, `hi` or `last`", and `pair`, `over`, `min`, `max`, `map`, `fold` and `select` get theirs. Messages cite the spec's v2.23 sections (R7 to R10).
- **Section R8 of the spec describes every library word**: one line per word with its signature and what it does (`str_split` keeps empty fields, `dict_add` counts from 0). The seven string words of v2.21 and `ex_is_text` had no description, so `--lookup` printed none; they have one now. Skill guide section 0d points to R8.
- **An argument label is not a token**: the LargeWord message and spec Part I say so (it never was one; the larger model's run believed otherwise and split words for it). The 60-token limit stays.
- **Verified**: every gate, gate R105 for the above, the release check with ASan, and the bootstrap quiz on two fresh Haiku agents (20 and 20).

## What changed in v2.23

How to learn the language: one spec, a reading method, and exercises to check what was read. No compiler change.

- **One spec, `spec/scrooge_spec.md`, with no version in its file name** (the version is in its title). Part I (sections 1 to 10) is the rules, each with an example and its error, read once end to end; Part II is the reference: every primitive (R7), the library (R8), every error class (R9), the reserved words (R10), worked examples, files and arguments. It replaces `scrooge_core.md` and `scrooge_spec_v2_22.txt`, which repeated each other (85 KB against 125 KB). Part I now says how `cons` builds a Block (the value in front, so a Block built in a loop is in reverse order), which the merge had left to a parenthesis in the primitives.
- **The README's "Start here" is a method**, with the size of each step: Part I of the spec; the skill guide's sections 0 to 2f (the rest when the task reaches it); the library through section 0d, `library/vec.sg` and `--lookup`; the cheat sheet as the recap; a program like yours; the exercises; a crib note of the ten rules you are most likely to get wrong. After a context compaction, read the cheat sheet and the crib note again. The skill guide's section 0 says the same, and gives `hwrite`'s parameters their real names.
- **`learn/`**: ten small programs. For eight, predict the output and run it; two are rejected and are to be fixed from the message. `learn/ANSWERS.md` gives each answer and the section of the spec it comes from. `doc_check` checks them.
- **Verified** with the bootstrap quiz (20 tasks, no compiler), on fresh Haiku agents: the v2.22 docs in their order 20 and 20; the v2.23 docs 19 and 19, both losing the `cons` task, and after the `cons` rule was added, 20 and 20.

## What changed in v2.22

The bootstrap material, for an agent that maintains a Scrooge program it did not write.

- **`examples/tiny/`**: an interpreter for a small language of integers (variables, `print`, `if`/`else`, `while`), in six modules: tokens, a tree with kinds (`#enum` and one `#record`), recursive descent with `( node ok )` from every rule, an evaluator with a step limit, errors with line and column, a region per run. Every module has tests that start from source text; `DESIGN.md` ends with the steps of a change (a new operator, statement or error).
- **`spec/scrooge_core.md`**: the rules a program needs (42 KB), each with an example and the error class the checker gives; no history. The full spec stays as the reference (the library, files, arguments, details); the README, cheat sheet and skill guide send a newcomer to Core first. Its code blocks are checked by the docs gate, the rejected ones too (they must be rejected).
- **`quiz/`** (dev repository): 20 tasks for a fresh agent that has read only the docs, with no compiler (predict an output, find the bug, write a word, choose a library word), graded by `grade.py`, to run at every release.
- **Fixed in the docs**: the cheat sheet's `"\0"` (it is the character `0`, code 48) and `hwrite` labels (`:ptr :index :value`); the skill guide's record setters (the record first, the value last), `by_age`'s input types, and three file words that do not exist; the spec's "mixed int/float math promotes to float" (it is a TypeError when both types are known) and `Name_member`.

## What changed in v2.21

The library, from the SQL benchmark (both Scrooge runs wrote their own case-insensitive comparison and trimming) and the maintenance runs (agents read a lexicon's source to learn its layout).

- **String words** in `strings`: `str_trim`, `str_starts_with`, `str_ends_with`, `str_to_lower`, `str_to_upper`, `str_eq_nocase`, `str_cmp_nocase` (ASCII; the comparison gives -1, 0 or 1 as `sort_cmp`).
- **Lexicon headers.** `vec.sg`, `dict.sg` and `strings.sg` begin with their purpose, layout, invariants and costs.
- **Named codes in dict.** The slot states and key kinds have names (`_slot_live`, `_kind_block`, ...) instead of bare numbers.
- **Library tests.** `library/tests/vec_test.sg`, `dict_test.sg`, `strings_test.sg`: each lexicon's words in use, run with `--test`.
- **Fixed**: v2.19's UnusedName warned on a loop's state read only in its `until [ ]` test.
- **Fixed**: AllocInLoop warned, in a module checked alone, on an entry word that only the module's tests call (a lexer that builds its token list); a test runs once. Nor does it warn, in a file, on a word of a module the file uses but never calls.

## What changed in v2.20

From the SQL benchmark's runtime friction (a run found half of its real bugs by cutting the program in two) and the maintenance reports.

- **The word chain after every stop.** An `ABORT:` (a library word's own check, such as `vec_get`'s index check, or the program's `abort`) is followed by the running words, as a `Fatal:` fault was.
- **Every word and every call line in an -O0 build.** An `-O0` build, and so every `--test`, records each word, the small ones compiled in place included, and the line it was called from: `in #third (defined line 2), called from prog.sg line 3 (in #middle)`. An optimised build shows the words that call others, and says to build with `-O0` for the rest.
- **A failed check says where it is.** `expect`, `expect_eq` and `expect_near` print the file, line and test word of the check that failed (`t.sg line 4 (in #test_up): a goes up: got 129, want 65`), through the new primitive `call_place`.
- **`--edit` steps** `after NAME` (new words go after that word, in order) and `head` (the comment lines that follow replace the file's leading comment).
- **Fixed**: v2.19's EagerGuard warned on a test's checks joined by `and` (`v vec_len 1 "one" expect_eq` then `v 0 vec_get 5 "five" expect_eq and`), the commonest test shape; a check's flag is not a guard.

## What changed in v2.19

From the SQL benchmark's friction logs, the maintenance reports and the tenth small-task round: warnings that catch wrong programs, and messages that give the fix.

- **New warnings** (each accepted program here ran and answered wrong, or stopped):
  - `UnusedName`: a frame none of whose names is read (`] -> [ at ]` at the end of a branch; the value below it became the result).
  - `EagerGuard`: `v vec_len 0 > v 0 vec_get ... and` runs the read even when the length check fails; `and_then [ ]` runs it only when needed.
  - `ThreeWayLess`: a sort's `less` word that ends with `sort_cmp` (-1 and 1 are both true).
- **Warnings ranked.** With more than 20 warnings, the style and speed classes (LargeWord, ShortName, SimilarWords, UnusedWordTemplate, AllocInLoop) are counted on one `WARNING summary` line, and the warnings that catch wrong programs come in full; `--all-warnings` lists every one.
- **Messages:**
  - Uneven cond branches name the values each leaves, a cond nested in a branch included (`( (-1 or y) )`), each branch on its own.
  - ArgumentLabel gives the label to write (`change :left to :a`, `write el :ns`), says a label never moves a value, and that calls of fewer than 4 inputs need none.
  - A bracket error in an `--edit` script names the definition and the depth of `[ ]` at the end of each of its lines; a line left outside a definition by an early `end` (an `end` input or frame name, `] end`) names that `end`.
  - Test words: a check with no message (`expect_eq` given two values), a bare comparison after the last check, and the missing `and` on several lines now in the module's own line numbers.
  - A result named like a frame name (`-> [ start ]` as the last line) says that a frame takes its values off the stack.
  - `--show "#enum Kw"` works; `--show NAME util.sg` shows a library word; a miss lists similar names.

## What changed in v2.18

From the maintenance benchmark (three engines, Go and two Scrooge SQL engines, each changed by an agent that had not written it) and the SQL benchmark's friction logs.

- **An edit checks the files that load the edited one.** `--edit` of a module checks the files beside it, or one folder up, that `use` it; deleting a word another module calls is refused, with the caller and its error shown. When the program is rejected already, an edit is written only if no more words get errors (before, a later edit wrote its new errors into a program already rejected).
- **New tools for finding your way in a program you did not write:**
  - `--map MAIN`: the program's files (lines, words, tests, uses, records), its entry words, and the words that neither the top-level code nor any test reaches.
  - `--callers NAME MAIN`: every use of a word or type across the modules, with the word each use is in (calls, `'NAME` passed as a word, type tags).
  - `--words` shows the first line of each word's comment.
- **Fixed**: `--test --deep` ran a module's tests twice when two files reached it by different spellings of its path (`./src/x.sg` and `src/x.sg`).

## What changed in v2.17

From the ninth small-task round (18 runs on v2.16, opencode with Qwen3.8-Flash-Next, all correct on the hidden cases).

- **The missing-`and` message now reaches real tests.** v2.16's message for a test word with an `and` missing looked only at the word's top level; tests that begin by binding what they open (`f_open_read -> [ fh ok ]`) have their checks after the binding, so it never appeared in the round. It does now.
- **Fixed**:
  - A Bytes, Ints, Floats, Vec, Dict, Float or File value passed as a dict key was accepted and stopped the program at run time; it is a TypeError that points to `bytes_to_block`.
  - `--edit` on a file with a comment never closed added a changed word a second time at the end (the definitions after the comment cannot be found); it refuses and names the comment.
  - `--edit` with `rename` was refused for a local of the same name in a module that does not use the word's module, and named one conflict per try; such files are left alone, and every conflict is named at once.
- **New warning** `LikelySwapped`: a container parameter given a value of unknown kind while a parameter that takes any value gets that container (`3 value_of keys vec_push`).
- **Messages**: a check that takes the flag of the check before it (`x 0 > "positive" expect_eq and`) is named, with the `expect` form for a flag; one value too many before a call says that the value the call wants is one deeper, where it was only a TypeError on the deepest parameter; a carried loop name the body never writes is named; an `--edit` script line that is neither a definition nor a step says that an edit gives the whole word again; the postfix-order hint shows the values written after the call instead of miscounting them.

## What changed in v2.16

From the friction logs of the eighth small-task round (55 runs on v2.15, opencode with Qwen3.8-Flash-Next; 53 of 55 correct), and one decision by the project's owner.

- **`--test` gives up after 60 s** (owner's decision; 600 s before): agents' shells stop waiting at about 120 s, so the tool, not the shell, now names a test that hangs. Each PASS or FAIL line is shown as its test ends, so a run cut short keeps the results before it, and a test program left behind by a killed `--test` stops by itself.
- **A test word with an `and` missing** (the costliest error of the round, about 100 rejected calls): the ArityMismatch now says that each check after the first is followed by `and`, the first by none, and names the lines that need one or the `and` to remove.
- **Fixed**:
  - `--edit FILE` with `delete _x` deleted another module's private `_x` when FILE had none; a private word is now deleted only in its own module (or after `into`).
  - `--edit` replacing a word whose old definition binds `end` as an input (`( pos:Int end:Int -- f:Int ) pos end < end`) left ` < end` behind; it is replaced whole.
  - A region that leaves an enum value or a `#type X Int` value was a RegionEscape; these are numbers.
  - `--words` counted a word reference (`'less`) as a token, `LargeWord` did not; both count alike now.
  - `rename x _x` was refused when another module has its own `_x`; private names clash only within their module (a word that other files call stays public).
  - `AllocInLoop` warned through `vec_sort_by_ctx`, whose `hmark ... hrelease` frees what it allocates.
  - An unknown `--option` was ignored, and with a value it read as a second source file; it is refused and the nearest options named.
  - `--edit` adds a new word with a blank line above it when the file separates its words so.
- **Messages**: a loop body that leaves a value names it and the line that pushed it, and gives the carried-value form only as an aside; a type or label error that explains an ArityMismatch comes first, and a misplaced label is preferred to the TypeError it causes; an input the body never pushes is named ("write it before `ints_set`"); a second bound before a carried `[times|` is pointed out; `similar:` suggests the word's own input and frame names; a word named `_test_...` with a test's shape draws `NotATest`; a character literal with a character glued after it (`'-'.`) says so; an unclosed `[` gives its column; a labelled `"msg" :msg expect_stop` says to drop the label; `--check-only` of a program notes that its modules' tests are not checked (`--test --deep`).
- **Docs**: `vec_sort_by_ctx`'s order word returns a flag, not -1/0/1, and the sort is stable; `freadline` and `freadline_into` read the bytes after the last newline as one more line; `str_to_int` takes a start and a count, its ok=0 cases, and its silent wrap past 19 digits; the cheat sheet says that inputs leave the stack when a word starts, that `"\0"` in a string is not a NUL, and gives a test of three checks.

## What changed in v2.15

Faster dictionaries and string parsing, from the scrooge-nextgen study (which also concluded that the C backend stays: the emitted C is at C parity where it matters, and the measured gaps are in library containers).

- **Four library inner loops run in C.** `dict` hashes a string key with `block_fnv` and walks its probe path with `dict_probe`; `str_to_int` reads its digits with `block_digits`; `str_split` finds each separator with `block_rfind`. Each is one call where the library made one checked `block_get` or `hread` per character or slot. Results are unchanged, including the order `dict_keys` gives (it follows the hash), the values of overflowing digit strings, and every fault message of `str_to_int` on a range past the end. Measured on the small-task reference programs at their largest cases, in four code layouts each: ledger 1.44x, lru 1.38x, intervals 1.32x, topo 1.16x, calc 1.04x faster; b64, maze, sortby and vm unchanged; one of the SQL engines in the performance set 24% faster. Build time unchanged, except topo +5%.
- **New primitives** (spec section 7, "Library loops in C"): `block_fnv`, `dict_probe`, `block_digits`, `block_rfind`. They are reserved words now. A program uses the `dict` and `strings` words, which call them; `block_rfind` (the last index of a value in a range, or -1) is also useful on its own.
- **Docs**: the skill guide says that `--profile` times include calls the normal build does not make (it compiles small words in place), so trust its counts and time the normal build to judge a change.
- **Build**: the arm64 compiler can be cross-built with zig when the GNU cross compiler is not installed (static, musl).

## What changed in v2.14

From the friction logs of the seventh small-task round (55 runs on v2.13) and a round with a stronger agent (19 runs), and two decisions by the project's owner.

- **Test words have no token limit** (owner's decision): `LargeWord` counts tokens only for words that are not `#test_` words; a test keeps the nesting limit. Every run of the stronger agent split test words of six to ten checks to silence the warning.
- **`=` across kinds is a TypeError** (owner's decision): `=` or `!=` between a Block or a Bytes and a value of another known kind (a Bytes with a string, a string with a character code) was accepted and always unequal.
- **Fixed**:
  - The `--edit` step `use "NAME"` did nothing when the file held the string `"NAME"` anywhere ("the script changes nothing"). It is the step the v2.13 scope message prescribes. The new line goes after the last use line.
  - `rename` of a type renamed only its declaration; it now renames the type tags of signatures and the words the declaration makes (`Pt_new`, `Pt_x`, `CmdKind_open`).
  - The scope message could tell a module to `use` the program's own file, which made a cycle that skipped the top-level-code refusal. Such a `use` is refused, and the message says to move the word.
  - A module checked on its own that calls a sibling module's word was told to write the word; it now names the module and the `use` line.
  - `UnusedWordTemplate` warned on a template that only another module's tests call.
  - A second source file on the command line was ignored (`--profile build/x prog.sg` built prog and said nothing about build/x); it is refused, with `-o` suggested.
- **Messages**: a setter given the value before the record says that a setter takes the record first, and an Int given for an array field says to make the array; swapped arguments give the TypeError that says so, without a label error first; a word written before its arguments on the same line is pointed out (postfix); `'~` names its missing closing quote, and `'n` that names no word suggests the character; a bare `Word` parameter type asks for its signature; an enum member with another prefix names the right one; a record field named `end` is named; an unknown lexicon lists the library's; the DuplicateWordError no longer reads against the scope rule; `--show` with two names says it takes one; a file that defines `#main` and never calls it is warned about at `--check-only`; a refused `--edit` ends with "nothing written".
- **Docs**: a definition in an `--edit` script replaces the word on its own (no `delete`); no word may call a test; a field may not be named `end`; a read from stdin flushes stdout, so collect output in a StrBuf.

## What changed in v2.13

From the friction logs of the sixth small-task round (55 runs on v2.12, including four new tasks), and two decisions by the project's owner.

- **Scope of a file** (owner's decision on the one-form rule): every file, the program's own included, calls only its own words and those of the modules and lexicons in its own `use` lines. A module could call a word of a module or lexicon that only another file used, because the modules are joined into one program; the module alone was refused. The message names the file to add the `use` line to, and the `--edit` step that adds it. An input named like a word of a module the file does not use is an input.
- **No top-level code in a used module** (owner's decision): it ran before the program's own code, which the spec never said. It is a ParseError naming the line.
- **Stop tests read standard output too** (owner's decision): `"msg" expect_stop` passes when the program stops with msg in its output or its error output. A failing stop test shows the start of both.
- **Refused at the check**: a word named `test_` that is not of the test shape `( -- ok:Int )`; it used to build and then `--test` refused the whole file.
- **Fixed**:
  - `--edit` of a word with word parameters (a template) was refused with "unknown word" for every word of the file, its modules or its lexicons that the body called, unless a caller came in the same script.
  - `--edit` into a module with no words and a header comment of three or more lines put the new words inside the comment, in reverse order.
  - A missing `end` on the last word of the program was reported in a module, at a template's instance.
  - `--log` wrote an argument with a newline as several lines, breaking the row.
- **Messages**: a call short of an argument inside a loop names the call, its inputs and the missing one, as it does outside a loop; a loop's carried values left at the end of a word are named as such, with `-> [ ... ]` to bind or drop them; the missing input of a call in a cond branch is named; an input named `end` is a ReservedWordIdentifierError, not "stray end"; a word reference written before the other arguments (`'inc 3 add2`) is shown where it goes; `--show` of a private library word shows it, and of an unknown name says so; `--words` gives no token count for a declaration; `expect_eq` prints a Block inside a Block with its elements.
- **Docs**: `select` (flag last) in the cheat sheet; a carried `[for|` loop with its start below the bounds; `freadline_into` keeps the array's length; the `less` word of `sort_by` is a flag, not a three-way comparison; give `--test-timeout`.

## What changed in v2.12

One form for binding a word's inputs (approved by the project's owner, the question left open in v2.11).

- **Refused**: a written entry frame that names every input by its own name, in order, while the body uses them: `#inc ( x:Int -- y:Int ) -> [ x ] x 1 + end`. The implicit entry frame does exactly that, so the frame is a second spelling of the same thing; delete it. It is reported with the program's other errors, not instead of them.
- **Unchanged**: a written entry frame that renames the inputs (`-> [ lo hi ]`) or binds an unused one to `_` (`-> [ id _ ]`, as `UnusedInput` suggests), and a frame on a word whose body never uses its inputs.
- The message for an input used in a body that begins with its own frame no longer suggests writing a frame of all the inputs.

## What changed in v2.11

From the small-task suite's fifth round (the same seven tasks and five runs each, by opencode with the small local Qwen model, on v2.10; 34 of 35 correct on every hidden case, the 35th a bug of the program's own). A program that the checker let through and that then crashed is now refused, `--edit` no longer loses or duplicates a word, and the build log counts every rejection.

- **Refused** (each was accepted):
  - a word passed to `sort_by_ctx` or `vec_sort_by_ctx` whose context input is not the type of the context value given (`#before ( left:Int right:Int graph:G -- f )` with a G as the context); the program stopped with `hread address must be a Ptr`. The library declares `ctx:c less:Word(c,Unknown,Unknown--Int)`: a one-letter lowercase type in a word-parameter word's signature takes the type of the word passed at that place;
  - a library lexicon's word passed as a word parameter with the wrong effect (`'is_digit` for `Word(Int,Int,Int--Int)`); it was an ArityMismatch inside the instance, now a TypeError at the call, as for a program word;
  - a result named after a reserved word (`-- end:Int`), as an input already was.
- **`--edit`**:
  - a script that defines a word and later deletes it is refused; the word was lost, with an ACCEPT;
  - a definition replaces an old one that has no `end` up to the next definition; it was added as a second copy, and a `delete` then removed the good one;
  - a `use` step goes above the comment of the file's first word, not between the comment and its word;
  - in a file with no definition left, a new word goes above the top-level code, not after it;
  - `delete NAME` after `into FILE` deletes the one in that file;
  - `rename` says when the script itself defines NEW before the rename (put the rename first), and that a public word in two files is a duplicate (delete one), instead of sending the agent between two refusals.
- **Design decisions from the round** (approved by the project's owner):
  - an input named like a word of a module that its file does not use is no longer `AliasShadowsWord`: the file cannot call that word, so the name hides nothing (ledger-1 lost 9 calls to it);
  - a word with word parameters binds its inputs like any word, by the implicit entry frame; the spec no longer asks for a written `-> [ ... ]`;
  - a word with word parameters that is never called is checked for its names: an unknown word in it is an UnknownWordError (it was not checked at all);
  - new warning `UnusedInput`: an input that the entry frame binds and the body never reads (topo-5 pushed one input where another was meant, and crashed). Bind it to `_` in a written entry frame when it is not needed; the library's callbacks do;
  - `--show NAME` prints a library word's source (it pointed to `--lookup`).
- **`--log`** records REJECT for `--check-only a.sg b.sg` when a later file is rejected; it took the first file's ACCEPT.
- **`--stack`** shows the false branch's own stack when a cond's branches differ; its last line showed the true branch's.
- **Messages**:
  - an ArityMismatch adds the first call that does not fit (a TypeError or ArgumentLabel that the stack error hid), as its likely cause;
  - two bounds for `[times|` or `[find|` (`0 5 [times| i |`) say that the loop takes one, the count;
  - `ForBounds` on `0 n 0 [for| i w |` asks whether a carried start is after the bounds;
  - a call short of values in the body of `when` or `unless` names that body, not "the false branch of the cond";
  - an unknown record word names the record's own word (`Probe_width_set` for `Maze_width_set`) or lists the record's fields;
  - a word colliding with a lexicon's word names the file that uses the lexicon;
  - a glued `]end` is named in the "no end" error;
  - `--test` on a file with an unclosed comment gives the ParseError, and `--words` does too (it printed nothing); `--test` on a program with no tests of its own points to `--test --deep`;
  - `--lookup at` (and the other removed spellings of `block_get` and `block_set`) says it is gone; `#at` no longer says "kept for older programs";
  - `neg`, `negate`, `between` and `in_range` say how to write them.
- **Docs**: `--lookup bytes_read` says a count below the one asked for is not the end of input; `--lookup sort_cmp` says how to use it as a `less` word; the cheat sheet shows that `--lookup` takes several names; the spec describes type variables in word-parameter signatures.

## What changed in v2.10

From the small-task suite's fourth round (the same seven tasks and five runs each, by opencode with the small local Qwen model, again on v2.08; 35 of 35 correct on every hidden case). One kind of program that the checker let through and that then stopped at run time is now refused, and the tools find more and refuse what they used to drop.

- **Refused** (each was accepted):
  - a frame, or a loop's start values inside a cond branch, that would take values from below the word's inputs (`n drop -> [ x ] 1 2`, or `1 1 n [for| i a b |` in an else branch, one start value short); the program stopped with `Stack underflow`. A call there was already refused;
  - a read of the discard name `_` (`three -> [ _ _ kind ] _ kind +` read the first `_`); `_` may still be listed any number of times;
  - an empty frame list, `-> [ ]`, which bound and dropped nothing;
  - a cond with nothing in either branch, as `when [ ]` already was; one empty branch stays legal.
- **`--edit`**:
  - a `test_` word is replaced only in the file being edited (`into`), as a `_` word is; it replaced another module's test of the same name;
  - a comment cut off from its definition by a blank line, or set before a step, is refused; it was dropped, or called "no definition";
  - `delete NAME` on a file that does not parse says so, instead of "no definition";
  - `delete` no longer leaves a run of blank lines;
  - deleting a word and defining it again in its place says that `--edit` does not reorder a file.
- **`--lookup NAME FILE`** finds the words of the modules FILE uses, and the words a `#record` generates when a field's type is a lexicon's (`Vec`, `Dict`); both were "no word".
- **`UnusedWordTemplate`** is not given, in a program that uses a module, for a word with word parameters that the module's own test calls (`--test` of the module checks it); two runs deleted a tested word to silence it.
- **Messages**:
  - `#test_ test_a ( -- ok:Int )` says the name is one token after `#` (the message repeated the mistake), and `--test` shows that error instead of a bad test shape;
  - a body that never names its input says the input stays on the stack, instead of "a value pushed for a call that did not take it";
  - `[for|` with one bound names the loop and its two bounds;
  - `--stack` shows the stack after a cond takes its flag on the `cond [` line, and lists the instances of a word with word parameters;
  - a swapped call to a record's setter gives only the order diagnosis, without a field hint pointing the other way;
  - AliasShadowsWord calls an input an input, and names the module of the word it hides;
  - a Bytes, Ints, Floats or Block field started with `hnull` is reported at the field, with the form to use;
  - `#a` written as a call says to drop the `#`; `->[` says to write `-> [`;
  - `expect_eq` given a flag and a message points to `expect`;
  - `--show NAME` with no file, for a library word, points to `--lookup`.
- **Docs**: `--lookup bytes_read` says that the array keeps its length (keep the total of got) and that start + count must fit; `bytes_resize` and its kind say the elements kept; `=` and `!=` say Blocks compare element by element. The spec and the skill guide say a program's check leaves its modules' tests out (`--test --deep MAIN` runs them).

## What changed in v2.09

From the small-task suite's third round (seven tasks, five runs each, by opencode with the small local Qwen model, on v2.08; 34 of 35 correct on every hidden case, the 35th a bug of the program's own). Five kinds of wrong program that the checker let through are now refused, the editor no longer loses or silently drops work, and several messages say what is wrong.

- **Refused** (each was accepted and failed when run, or ran wrongly):
  - a result whose type the body is known to leave, but differently from the signature (`#wrap ( -- raw:Bytes ) 5 end`); only the number of results was checked. An Unknown (from `hread`) may still be asserted, and a word whose body is one integer may still be a `File` constant (`#f_stdout ( -- fh:File ) 1 end`);
  - a flag that is not an Int, for `cond`, `when`, `unless`, `and_then` and `or_else` (an enum value, a Block); the message shows the comparison to write;
  - a frame list holding something other than names (`-> [ x | ]`, `-> [ 0 ]`), or a name glued to its `]` (`-> [ q m]`);
  - `[fold|` or `[map|` over an Int (or a Bytes); the message says how to repeat n times;
  - a word that calls a test (`#test_x ( -- ok:Int )`) in a single file (`TestWordCalled`), as `--test` already refused it; through a module, the error says why. Top-level code may still run a test, and a `test_` word of another shape is still an ordinary word.
- **`--edit`**:
  - two edits in one directory at once no longer lose one of them (a change was lost every time, or the compiler crashed on its temporary file); they now run one after the other;
  - a line that is neither a definition nor a step (`renam a b`, `replace #w`) is refused and named by its script line; it was dropped, and the edit said ACCEPT;
  - `rename` of a module word that a file beside it calls is refused (the edit said ACCEPT and the program no longer built); run it on the program;
  - `rename` refused for a local of the same name says how to go on.
- **`--log`**: calls at once on a new log write one header.
- **Messages**:
  - a record given where one of its fields is wanted names the field (`Out_buf gives its Bytes field`); the "is not a Ptr" hint is given only where the record's base type is wanted;
  - `block_get` with its arguments swapped gives one error, saying it is the order;
  - a find loop over a Block is called a find loop, and the message gives the length word;
  - a record field whose initial value takes inputs (`d Dict 1 dict_new`) says so, instead of an error inside the generated `T_new`;
  - `#struct Line from:Int to:Int end` shows the `name Type` form;
  - `expect_eq` without its message says the message is the likelier missing value;
  - a test that returns 0 with nothing printed says so, and a timeout names the test that was running;
  - an unknown word in a fold body no longer brings a false ArityMismatch;
  - a frame name that is a reserved word says to rename it (`stop` or `hi` for `end`);
  - AllocInLoop on storage grown by hand names `ints_resize` (and the Bytes and Floats ones);
  - `use "graph"` from a probe directory suggests `use "../src/graph"`;
  - `--show` of a library word points to `--lookup`; `--fmt FILE --check` works in either order;
  - `--lookup bytes_read` says a count of 0 also returns 0; `--lookup fclose` says what ok means.
- **Docs**: dict keys compare as `=` does; the 65,536-call limit on recursion that is not a tail call; the cheat sheet's test example has three checks; a probe uses a module by its path; where `--edit` adds a new word; binding a name again in a frame is legal.

## What changed in v2.08

From the small-task suite's second round (seven tasks, five runs each, by opencode with the small local Qwen model, on v2.07; 35 of 35 correct on every hidden case). No language change: one case of wrong code is fixed, one more misuse is refused before the program runs, and several messages say what is wrong where it is.

- **Wrong code fixed: a program word no longer changes a library word.** A program that defined `#key` and used `dict` was accepted, then stopped in `dict_set` (`hread address must be a Ptr`): `dict_hash`'s input `key` called the program's word. A library word's input and frame names are now its own. The same through a word-parameter word (`#mid` beside `vec_sort_by_ctx`) was refused with errors inside vec.sg; it now builds.
- **Refused**: `block_get` and `block_set` on a Bytes, Ints or Floats (accepted, then `Fatal: block_get operand must be a Block`); the message names `bytes_get` / `ints_set`. A file that uses itself (`use "ex"` in ex.sg), also as an `--edit` use step.
- **Messages**:
  - a word reference that names no word (`'by_name` for `_by_name`) is reported at the call, with similar names; it was reported inside the library's vec.sg;
  - an unknown word no longer brings a false ArityMismatch in the same word (`cond branches have unequal net effect`);
  - `|]` and `print_int]` are named as one word that closes nothing;
  - a loop header name already bound outside the loop says so, instead of suggesting the same header;
  - a label on a word reference (`'dbl :one app`) says to drop it;
  - `--edit` of a module names the files beside it that use it and were not checked;
  - the missing-`use` message says an `--edit` script can add the line.
- **Docs**: the last call of a cond, when or unless branch that ends a word is in tail position (spec §3); the skill guide gave v2.06 for the cond-branch rule, which came in v2.05.

## What changed in v2.07

From the small-task suite's first full round (seven tasks, five runs each, by opencode and by crush with the small local Qwen model; 35 of 35 opencode runs correct on every hidden case). One construct changes form, and three kinds of program that built before are now refused; the messages say what to write.

- **A fold's start value goes before its Block**, like a loop's carried value: `0 b [fold| i acc v _ | acc v + ]` (was `b [fold| i acc v _ | acc v + from 0 ]`), and with a context `0 ctx b [fold| i acc v ctx | .. ]`. So `from` is no longer reserved: it was the name the runs had refused most often (in both agents' rounds), as an input or a frame name. The old form gets a message that shows the new one; `--legacy-order` still reads it.
- **A word without inputs that calls itself in tail position is a loop**, as one with inputs always was. It used to nest a call per trip, and stopped with `Fatal: Max frames exceeded` after 65,536 trips (a run's reader died on its first large input, with no warning).
- **A compiler crash fixed**: a word with a word parameter whose entry frame named `end` could crash the checker (SIGSEGV), depending on memory; it is now the reserved-word error. One run lost eight calls to it and concluded that word parameters cannot be used in loops.
- **Refused**: a literal count of 0 or less before `[times|` (`limit 0 [times| i pos |`, carried start and count swapped, ran no trip); a fold's or map's context name that the body never uses (it took a value from below the Block); a `[ ... ]` holding code right after a cond's true-branch (the `else` left out; it was reported as a data literal holding code). `n 1 [for|`, a literal upper bound of 1 or less after a computed lower bound, draws `WARNING ForBounds`.
- **Free names**: the discard name `_` may be bound inside a loop body when it was bound before the loop (as in a cond branch since v2.05); the old Block-access spellings (`at`, `array_get`, ...) may name a loop's index or carried values, as they could inputs and frame values (a word still may not be named one of them; the message says so).
- **`--edit`**: a `use "NAME"` line in a script adds that use line (it was dropped, and the edit reported ACCEPT); a script with an unclosed `{` comment says so, as `--check-only` does (it said "unbalanced brackets" or "changes nothing").
- **Messages**: a reserved word as an input names the word and the input (with two or more inputs it said "used as a frame alias"); `else` after a `when` or `unless` body says they take no else-branch; a fold or map header with the wrong number of names says how many it has; `--lookup` knows `find`, `region`, `until` and `while`, and `--lookup from` gives the new fold form.
- **Docs**: the spec said word parameters may be bound by an implicit entry frame (the compiler requires it written out); the skill guide said `use` loads from the program's directory (from the directory of the file that says it) and that `bytes_read` calls its Bytes `a` (`array`).

## What changed in v2.06

From the first runs of a small-task suite (four runs of one short task, a ledger, by opencode with the small local Qwen model; all four correct on every hidden case). One kind of program that built before is now refused, as it was wrong each time it was found.

- **`[find| ... ] 0 =` is refused** (`FindCompare`): `[find|` leaves the first matching index or -1, so `0 =` asks whether index 0 matched, not whether nothing did. Three of the four runs wrote it to mean "no byte is bad", and every valid line came out wrong until their own tests caught it. Write `0 <` for none and `0 >=` for found; to ask about index 0 itself, bind the index first. The same holds for `0 !=`, `0 >` and `0 <=`.
- **`--edit` replaces or deletes an old definition that used `end` as a name whole.** Such a definition was cut short at that `end`, and the rest stayed in the file as stray `] end` text that had to be deleted by hand (three of the four runs).
- **`--lookup` takes several names** (`--lookup dict_new vec_push`, or the flag repeated), and **`--fmt` and `--words` take several files**; before, the second name or file was a usage error.
- **`int_to_str` of the smallest Int** (-9223372036854775808) gave the digits; it looped until memory ran out, because the value's negation overflows to itself (found while checking a task of the suite). `int_to_str_pad` too.
- **Messages**: `]]]` written without spaces says it is one word and to write `] ] ]` (it said only "unterminated [ block"); a record field of a library type such as `Dict` without `use "dict"` says which `use` to add; `--lookup mod` (or `rem`, `%`) names the remainder `\` and says it is floored.
- **Docs**: a record field may not be named size, new, of or raw (the record's own words); the spec, skill guide and cheat sheet say how to test a `[find|` result.

## What changed in v2.05

From six runs on v2.04: SQL by agy with low and with high thinking, by crush and by opencode with the small local Qwen model, and gzip and QMNIST by crush (every SQL run 8884/8884; QMNIST Track B test 99.02%). One kind of program that built before is now refused, as it was a bug each time it was found.

- **A frame name rebound inside a cond branch is refused** (`AliasRebindsOuter`, as in a loop body): `0 -> [ m ] x 3 > cond [ 1 -> [ m ] ] else [ ] m` left `m` at 0, because the branch's `m` is a new name that ends at `]`. A SQL run's join ignored a filter this way, and an older run's planner kept a negative table index. Let both branches leave the value and bind it after the cond: `x 3 > cond [ 1 ] else [ m ] -> [ m2 ]`. The discard name `_` is exempt.
- **`-O0` builds say they run slower**: `note: built with -O0, which runs 10 to 40 times slower than the default`. Two runs timed an `-O0` build (a SQL engine: 541 s against about 35 s; gzip: 45.5 s against 1.96 s). The README and the skill guide no longer show `-O0` as the build to develop with; `--check-only` and `--test` are the fast checks.
- **`--edit` with `into src/x.sg`** (a path from the current directory while MAIN is in `src/`) crashed with an unhandled IOError. A path relative to MAIN's directory or to the current one is now taken, and any other is an error that lists the program's files.
- **`--test` no longer fails a test that prints without a newline**: its output was glued to the PASS line (`600PASS test_a`), which was missed, and the test was reported as having ended the program. Stop tests are counted as the others are: `0 failed, 1 passed (stop tests)`, not `0 of 1 stop test failed`.
- **`--apropos "float argument"` finds `arg_float_or`**: each word of a quoted phrase is a term, and the args lexicon's descriptions say "command-line". The QMNIST run found no float flag reader and passed integers over 10000 instead.
- **Messages**: a short call in a cond branch whose branches differ is one error, not two (the first read like a fault of the signature); a program's own error is no longer repeated from inside a library lexicon (`vec.sg line 97`); a Block given where a Bytes is wanted names `bytes_from_block`, and the reverse `bytes_to_block`; NothingRuns on `--loops` or `--profile` of a module says to give the program's main file.
- **Docs**: `freadline` keeps a `\r` before the newline; the skill guide's argument row adds `arg_float_or`.

## What changed in v2.04

From reading the four qwen38fn runs on v2.01 for what the agents actually did, not what they reported. In each, the longest stretch went to a compiler "quirk" that does not exist, built from a program the checker accepted or a message that did not name the cause. Three kinds of program that built before are now refused, each a likely bug; the messages say what to write.

- **`block_get` and `block_set` on a Vec, a record or another type of its own** are refused: `'block_get' indexes a Block, and a Vec is not one: a Vec's elements are read with vec_get`. It built and stopped at run time with `get (:) operand must be a block/list` (an old syntax, no line), which the SQL run read as a label bug for about 20 calls.
- **A value of the same type as the container it goes into needs its label**: `rows row :value vec_push` for a Vec pushed into a Vec of Vecs. The types cannot catch a swap there: the SQL run's `copy nxt vec_push` pushed the wrong Vec, and about 45 calls went to a "a cond inside a loop binds the wrong slot" theory. `--labels-required 0` turns this off with the other label rules.
- **A call inside a cond branch that runs short is named**, also in a branch that ends the program: `"msg" die` with a two-input `die` built and stopped with "Stack underflow" (QMNIST). In gzip a call one argument short in an else branch gave only `(true=1, false=0)`, and the agent concluded the die exemption was broken.
- **Unequal cond branches say what each leaves**: `the true branch leaves ( b ), the false branch ( b a )`, and point at `--stack WORD FILE`.
- **A build of a file with no top-level code is refused** (`NothingRuns`, a warning since v2.00): it said ACCEPT, ran nothing and exited 0. `--check-only` still accepts a module.
- **`--profile` counts allocations per word**: Blocks, heap cells and arrays made in each word, with the memory asked for. The SQL run spent about 150 calls finding 74 million row copies made by `keep row copy_row v push_if`, which copies whether or not it keeps.
- **`--help` lists every option**, grouped. It printed a usage line from v1.6x without `--lookup`, `--stack`, `--test` or `--edit`, which is what the SQL agent saw first. `compiler/scroogec_fast.md`, unchanged since v1.90, now points at `scroogec_fast.md` for the options.
- **`--edit` says it built nothing**: "checked: ACCEPT" was read as a build, and the gzip run ran an old binary for 7 calls.
- **Names from other languages are pointed to Scrooge's**: an unknown `println`, `parse_int`, `str_eq`, `split`, `time_ms`, `flush`, `strcat`, `mkdir` and a few more say what to use, as `%` did; `--lookup` and `--apropos` too. `--apropos` with no entry having every term lists those with the most (`--apropos standard error print` found nothing).
- **Docs**: `-O0` runs much slower (40 times in a numeric kernel), so only checks and small tests use it; after a context reset, re-read the cheatsheet; `-L` names the library, not your modules (`use "src/geo"`); the cheatsheet adds setters to the container-first rule, that `until` is tested before the first trip, and that every word on a line runs.

## What changed in v2.03

Nothing breaks.

- **Trigonometry, as a library lexicon**: `use "math"` gives `sin`, `cos`, `tan`, `atan`, `atan2 ( dy dx -- angle )` and `pi`. They are written in Scrooge with fdlibm's method. Against C's libm, sin and cos are within 1 unit in the last place, tan within 2, atan and atan2 within 3. `sin`, `cos` and `tan` stop the program for an angle over 1647099 (2^20 pi/2), where the result would lose precision; reduce such an angle first. Being library words, not primitives, the names stay free in programs that do not load `math`. Four SQL runs computed MD5's sine constants outside Scrooge (`floor(abs(sin(i)) 2^32)`); now `i sin abs 4294967296.0 * floor` gives all 64 exactly.
- **Float literals reach C exactly.** The compiler wrote each float literal into C with 16 significant digits, so a literal that needs 17 could become the neighbouring double: `1.5707963267341256` came out as `1.570796326734126`. It now writes 17 digits. Found while checking `math` against libm.
- **A library word's name is free in a file that does not use its lexicon.** An input named `reverse` (a `util` word) was refused even in a file without `use "util"`. Now the name is flagged only when the file loads that lexicon.

## What changed in v2.02

From four runs on v2.01 by the small local Qwen model: SQL (8884/8884), gzip (every test file), QMNIST (Track B 98.64%, meeting the target) and the same SQL task in Go. Nothing breaks, except a file with an unmatched `]`, which was silently accepted before.

- **An unmatched `]` is a ParseError at the bracket.** An extra `]` in a word was accepted, and a word after it lost the names of its inputs: the QMNIST run spent 4 builds on "the body begins with its own frame" in a word that had none.
- **`--test` refuses a stray `end`** as the build does. It blanked all top-level text, a stray `end` included, so a module passed its tests and was refused once another file used it.
- **A loop whose carried value was not pushed says so**: `len [times| k left |` now names the loop, the values it takes (the start of `left`, then the count) and how many it found.
- **A call that runs short inside a frame in a loop body is named.** `-> [ other ] a i other ints_get ints_set` now points at `ints_set`, which needed the array a second time. The QMNIST run bisected it with 4 probe files.
- **`nil` where a record is expected names `hnull`**: a record field that starts as `nil` is a ParseError that gives `parent Env 1 hnull`, and a call that passes `nil` for an `Env` says an absent `Env` is `hnull Env_of`.
- **`--edit` and `--program`**: `--edit MAIN.sg` already edits every module of MAIN, but the v2.01 docs wrongly offered `--program`. `--edit` with `--program` is now refused with the right command, in either order; before, `--program MAIN --edit MODULE` printed ACCEPT and wrote nothing. `--edit --help` lists the script steps.
- **Docs**: the `bytes_move` family is memmove (an LZ77 match that reads bytes it is writing needs a byte loop); a `hmark` difference is not an allocation count (`proc_peak_kb` gives the peak); `UnusedWordTemplate` on a module checked alone says the word is checked when the file that calls it is built.

## What changed in v2.01

From the small-Qwen runs on v1.99 and v2.00 (both passed 8884/8884) and the clean Claude run. Nothing breaks.

- **A sort whose order needs a value**: `vec_sort_by_ctx ( vec ctx less -- )` and `sort_by_ctx ( ptr start count ctx less -- )`. `less ( ctx a b -- f )` gets the context first: `rows terms 'row_before vec_sort_by_ctx`. ORDER BY needs its terms inside the comparator. Three runs worked around this with a hand-written merge sort or decorated keys, and one asked for exactly this. It is a library word with a compile-time word parameter, like `vec_sort_by`, not a run-time word value.
- **A loop whose body runs short names where**: the ArityMismatch now says at which word the stack runs short. When a `[fold|` or `[map|` with a context comes before that point, it says that one takes its context before its Block. The claude run's missing fold context was blamed on the loop around it.
- **`--edit` points at `delete`**: when an edit is refused because a word the script did not touch is now wrong, the refusal names it and says a `delete NAME` line removes it in the same edit. One Qwen run deleted obsolete words with sed twice, not knowing the step.
- **`--edit` names text it leaves behind**: when the old definition had been cut short by an `end` inside it, the `] end` text after the new one belongs to no definition, and the edit now says so.
- **`--explain ArityMismatch` covers loops and folds**: named loop state, and the context a fold or map takes.

## What changed in v2.00

From a run by a fresh Claude Opus 5.5 agent on v1.99 (8884/8884 in 6.8 s, 34 minutes). Nothing breaks, except a test suite whose `test_` word is called by another word.

- **A program that does nothing says so.** A file built with `-o` that defines words but has no top-level code (no `main` on its last line) builds, starts, runs nothing and exits 0. It now draws `WARNING NothingRuns`, with `--explain NothingRuns`. Three runs met this.
- **A `test_` helper is refused by `--test`.** A word named `test_...` is a test. One that another word calls is a helper, and `--test` ran it as a test: `#test_db ( -- n:Int )` passed whenever it returned non-zero. `--test` now names it and says to rename it.
- **String escapes are in the spec:** `\n`, `\t`, `\r`, `\"`, `\\`; any other `\c` is c.
- **The manifest is found next to the compiler**, as the library's files are. Without `-L`, run from another directory, `use "util"` found util.sg but not the manifest ("lists no lexicon util").

## What changed in v1.99

From two runs on v1.98 the same day: crush with Nemotron failed after 19 hours, and Antigravity with Argon passed 8884/8884 in 37 minutes. **Breaking:** the closing `?` after a cond is gone. A cond ends with its `]`. To migrate, delete each `?` (the library and examples are migrated).

- **One way to end a cond.** The optional `?` was a second spelling of the end of a cond. Nemotron took it, and then `end`, for cond closers (as `then` in Forth) and spent 93 rejections on it. A `?` is now a ParseError that says to delete it.
- **`end` mistaken for a cond closer is named.**
  - Every stray `end` in a file is reported in one pass; Nemotron fixed them one call at a time, 37 calls in a row.
  - After a `] end` the message says that `end` closes only a definition, so the `] end` ended the word.
  - An `end` inside an open `[`, followed by the definition's real `end`, says which `[` is open and to write `]`.
- **A cond ladder whose tests compare strings counts once**, as v1.97 meant: `word "all" = cond [ .. ] else [ word "any" = cond ...`. A string literal is a data block, which the ladder test did not accept.
- **AllocInLoop skips a word that always runs inside a region**: every call of it is inside a region, directly or through words that are. Calls from `#test_` words do not count. A parser's tail-recursive AST builders called within a per-query region no longer warn.
- **`expect_eq` shows Blocks**: a string as text in quotes, any other Block as its elements, instead of "(not a number)".
- **`--test` says how many warnings the build has**, which it does not show; `--check-only` lists them.

## What changed in v1.98

From the first v1.97 runs (sql agy-11, agy-12 and a Qwen run through opencode). Nothing breaks: every v1.97 program still builds.

- **A region may leave numbers and Blocks**: `db q region [ run_query ] -> [ ok err ]`. Four runs passed a pass/fail pair out of a region through a 2-cell buffer written inside it. A Block is reference counted and outlives the release. A heap value left by a region (a Ptr, record, compact array, Vec or Dict) is a RegionEscape, and a region still may not take values from below it.
- **`--edit` refuses a stale write**: it reads the files, applies the script, and writes them back. A file that changed in between (an append, a parallel tool call) is no longer overwritten by the older copy; nothing is written, and the edit says to run again.
- **`--edit` says when it replaced another file's word**: a "new" helper named like a word of an imported module replaces that word, as before. When the replacement has another signature and the edit is refused, the message now names the file and the word, and says to pick a name no file uses.
- **`--name-carries` finishes in one call**: loops inside loops, a latch peeked by its test (`until [ dup 1 = ] drop` becomes `until [ c 1 = ]`), and labels where the named values feed a call of 4 or more inputs. Migrating agy-11's v1.96 SQL engine took one call per file; it passes 8884/8884.
- **`#include` and `#define` are named as C**: a Scrooge file has no preamble or preprocessor, and `#` starts a word definition. One run spent 55 rejections on "word include missing signature". That message now shows the definition form.

## What changed in v1.97

From the v1.96 round and the friction analysis: against Go, Scrooge needed 7-19x the compiler calls for programs of the same size. The cost is in the number of names and stack positions an agent has to keep track of. **Breaking:** a loop body that takes a value from below the loop without naming it is now an error. `scroogec_fast --name-carries FILE` rewrites such loops into the new form.

- **A loop's state is named after its index** (one form): `0 10 [times| i sum | sum i + ]` leaves 45, and `0 1 20 [times| i a b | b a b + ] drop` leaves fib(20).
  - The names are bound, the deepest first, from the values below the bound(s).
  - The body leaves their next values and nothing else.
  - An `until`/`while` test sees them (`until [ sum 20 > ]`).
  - A body that reaches below the loop without names is an ArityMismatch that shows the named form. Six runs asked for this; a value left before `[times|` used to become the loop's state without a word.
- **One word, one job, up to 60 tokens.** The "under 30 tokens, one level" target is gone from the docs and the LargeWord message. A cond ladder (`a cond [ .. ] else [ b cond [ .. ] else [ .. ] ]`) counts as one level of nesting. Splitting cohesive steps to meet the old target cost 10-14% of every program in signatures alone, and agents built records only to carry parameters between the pieces.
- **`Name_field_add`** for every Int, Float or Scalar record field reads, adds and writes back in one word: `p 1.0 Pt_x_add`, `p 2 3 Pt_hits_add` for an indexed field. `p p Pt_x 1.0 + Pt_x_set` with one `p` too few was the commonest ArityMismatch of the qwen runs.
- **Small fixes:**
  - the names of the Block-access aliases removed in v1.83 (`at`, `list_get`, ...) are free for inputs and frames;
  - ArgumentOrder no longer looks at the operators, whose inputs ( left right ) name positions (`right hi <` warned);
  - `block_len` takes a Block, and a Bytes, Ints, Floats or Vec is a TypeError naming its own length word;
  - `rename` refuses a name that two files define (it renamed both, turning a module's test into a helper);
  - ShortName says it counts a word's inputs only, and an instance of a library template draws none of the library's warnings (the `sort_by` family's parameters are renamed).

## What changed in v1.96

From SQL crush-6 (v1.95) and its comparison with the same task in Go: Scrooge took 2x the agent turns and 8x the compiler calls for a program of the same size. 76% of its 1,693 parameters had one or two letters, after the skill guide had asked for meaningful names. Nothing breaks: every v1.95 program still builds; some draw a new warning.

- **`ShortName` warning**: a word of three or more inputs with a one-letter input name. The names are what labels, frame names, ArgumentOrder and every TypeError and ArityMismatch use: `parameter 'x' expects Int` says nothing. `--explain ShortName` shows the fix. The library's own helper words are renamed to pass it.
- **Names in the documentation, stronger**: the skill guide's section 1 now says why names matter in a stack language (a value on the stack has no name; the word's name and its parameters' names are all the meaning there is), for word names as well as parameters, with the measured cost. The cheat sheet and the rules file say it on their first screen, and the cheat sheet lists it as costly mistake 9.
- **UnknownWordError names the nearest words**: a field written bare names its field word (`nums` gives `Box_nums`), parts in another order (`print_str` gives `str_print`), and words of the same family (`vec_drain` gives `vec_clear`, `vec_len`, ...). For a word not written yet, it says that an `--edit` script can add it in the same edit. These were 10 of crush-6's 29 UnknownWordError calls.
- **`--edit` knows the types of the lexicons a file uses**: a `#record` with a `Vec` or `Dict` field was refused by `--edit` ("has type `Vec`; expected one of ..."), though the file built.

## What changed in v1.95

From SQL agy-9, the first run on v1.94: 8884/8884 in 33 s, but 15 GB of memory, because a region around each query failed and was dropped. **Breaking:** labels that name a primitive's or a library word's parameters by their old one-letter names (`:p :i :v` for `hwrite`, `:x` for `vec_push`, `:a :ao :b :bo :n` for `floats_dot`) are ArgumentLabel errors now; use the new names (`--lookup NAME` shows them).

- **Meaningful parameter names everywhere.** Every primitive, library word and generated word now names its parameters for what they are: `vec_set ( vec index value )`, `hwrite ( ptr index value )`, `bytes_fill ( array start count value )`, `bitshl ( value shift )`, `- ( left right )`, `floats_axpy ( dst doff src soff count scale )`, `Name_of ( base -- value )`, a record's `Name_field ( record index -- field )`. Labels, frame names and ArgumentOrder are checked against these names, so a name that matches now means something: `box 0 i vec_set` (a loop index stored as a value) drew an ArgumentOrder warning in v1.94, because `vec_set` took `( v i x )`. ArgumentOrder now checks the primitives too, except the commutative ones. The skill guide, the cheat sheet and the examples ask the same of your own words.
- **Collections keep their slot when they grow**: the new primitives `hresize ( ptr count -- )` and `bytes_resize` / `ints_resize` / `floats_resize ( array count -- )` resize an allocation in place, and Vec, Dict, list and StrBuf grow with them. A collection made before a `region [ ]` may now grow inside it: in v1.94, pushing a number onto an outer Vec inside a region was accepted and failed at run time when the Vec grew (its new cells were made inside the region and released at its end). With one region around each query, agy-9's engine runs in 302 MB instead of 15 GB. Growth no longer leaves the old cells behind either.
- **A program's private words no longer collide with a lexicon's**: `#_hex_digit` beside `use "strings"` was ACCEPTed and then failed in the C generator with a DuplicateWordError; a lexicon's `_` words are now private to it, as a module's are.
- **`--edit` with a terminal on stdin** stops with a message that shows the here-document form, instead of waiting for input with no word.
- **`--log`** records why a refused `--edit` was refused (the lines after "error: not written ...:"), not only that line.
- **Benchmark prompts** (measurement only): the report lists every warning of the final build by class, and the benchmark reruns the final timed run under the memory cap.

## What changed in v1.94

Examples only; the compiler and the library are those of v1.93.

- **Three idiom examples**, one file each with its tests, every word at most 30 tokens: `examples/tokens/tokens.sg` (a line of arithmetic into tokens: character literals, `[find|`, an `#enum`, the tokens as Ints arrays in one record), `examples/wordfreq/wordfreq.sg` (the most frequent words of a file: a line at a time, counting with a Dict, a table of `[ -count word ]` rows sorted by `vec_sort`, a `die` word with its stop test) and `examples/matvec/matvec.sg` (y = W x on Floats: `floats_dot` against a counted loop, the kernel passed as a word parameter, timing with `clock_ns`). The skill guide's section 0d and the README point to them.
- **wavstat's tests run from any directory**: each test writes the small WAV file it reads, instead of reading files by a path relative to this repository, so `--test --deep` works from a project's own directory.

## What changed in v1.93

From gzip agy-3, crush-6 and pi-3, the first runs on v1.92's documentation. Two new errors reject code that never did anything (an empty `when [ ]`, a `[for|` whose literal bounds run it zero times); every other v1.92 program still builds.

- **`--log FILE`** appends one tab-separated line per compiler call to FILE: the time, the seconds, the exit status, the verdict, the errors by class, the warnings, the arguments and the first error line. A three-line wrapper script that passes it on every call records a whole session; the benchmarks used a twenty-line script that read the same figures out of the printed text.
- **`--edit` on a rejected file says what is left**: when FILE was rejected before the edit and still is, the edit is written as before, and now the remaining errors are printed and the exit status is 1 (it was 0, so every edit needed a second call to see the errors: about 40 calls in one run).
- **`--edit` knows the program's records**: a `#record` given to `--edit` may have a field whose type is a record of another module (it was a ParseError, "expected one of Int Float ...").
- **An empty `when [ ]` or `unless [ ]` is a ParseError.** A word has no early return, so `flag when [ ]` before the work never skipped it: three bugs in one run.
- **`lo hi [for|` with literal bounds and lo >= hi is a ParseError** naming the count-down form: `16 1 [for|` ran zero times, silently, twice in one run.
- **ArgumentOrder warns on one name in another parameter's place**: `data path f_write_file`, which takes `( path str )`, wrote a file named by the data. Not for primitives, whose inputs have generic names, nor for a word's call to itself; a label (`path :str`) says it is meant. Only two names swapped were warned before.
- **Documentation**: a shift takes the value, then the count (`1 k bitshl` is 2^k, `k 1 bitshl` is 2k: two runs lost an hour each to it); a label checks and does not name the value; labels are each word's own parameter names (`--lookup`); `use` finds modules next to the file that says it, so a probe sits next to them, and two modules may use each other; a record field's count is a number of cells, 1 for a whole Bytes, Ints or Floats array.

## What changed in v1.92

From gzip crush-5 and pi-2 (qwen) and QMNIST agy-2, the first runs with no development advice in the prompt. Nothing breaks: every v1.91 program still builds.

- **Documentation for building a program, not only for the language.** The README is now where to start and the tools (this history moved here); the skill guide's new section 0d says which library words do which job (a file as a stream, bits, numbers from bytes, lists, tables, text, arguments, stopping with a message), section 0b asks for the library words of each layer in the design and for running the whole program early; `examples/wavstat/` is a whole program built that way, with its DESIGN.md. Both qwen runs wrote their own versions of library words, and one wrote a bit reader after reading that `bitread` "needs the whole file" (it reads a file too).
- **ArityMismatch after a field word** says so: when the value missing at a call is a record that a field word has just taken, the message names the field word and shows `st st St_x ...`. It was the commonest rejection in both qwen runs; the cheat sheet lists it as costly mistake 8.
- **AllocInLoop no longer counts code that ends the program**: an allocation in a `die` word (a strbuf for the message, then `1 exit`) or a branch ending in `abort`/`exit` runs once. v1.91 warned 10 and 15 times on two programs whose memory is flat.
- **`--edit` keeps a private word in its file**: a new `#_name` given to `--edit FILE` goes into FILE even when a module FILE loads has its own `_name`; it replaced that one before (and the check then failed in the other module). `into MODULE` first reaches the module's word.
- **A literal shift count outside 0..63 is a TypeError** that names the shift meant: `e 65536 bitshr` is always 0 ("to divide by 65536 shift by 16").
- **The spec says what `abort` prints**: `ABORT: ` and the message; a program with error lines of its own writes them (`f_stderr`, `fwrite`, `1 exit`).

## What changed in v1.91

From gzip agy-2, the first run on v1.90. **One breaking change**: `len` is now `block_len`.

- **`len` is renamed `block_len`**, like every other length (`bytes_len`, `ints_len`, `floats_len`, `vec_len`, `strbuf_len`), and `len` is free for a program's own names: every recent run named a parameter `len` and was rejected. A call of `len` says what to write.
- **`AllocInLoop` warning**: a word called on every trip of a loop (a times/for/find loop, a map or fold, or a word that calls itself) that allocates heap memory nothing frees, with the chain of calls that reaches the allocation. Two gzip runs allocated their code-length arrays once per DEFLATE block (6 and 50 KB a block, never freed) while their reports said they allocated nothing per block. Allocate once before the loop, or put `region [ ]` around one trip's work.
- **One word, one step**: the skill guide, spec, cheat sheet and the `LargeWord` message now state the small-words rule as a rule: a short sequence of calls with at most one `cond` or loop, under 30 tokens; a branch inside a branch is a word of its own. The 60-token limit is a backstop.

## What changed in v1.90

From the first gzip runs on v1.89 (crush-3, agy-1).

- **Character literals**: `'a'` is the Int 97, and `'\n'` `'\t'` `'\r'` `'\0'` `'\\'` `'\''` the codes of those characters. `'"'`, `'{'` and `'}'` are written 34, 123 and 125. A word reference `'name` has no closing quote, so the two never meet. (The v1.89 documents listed `'a'` as an Int literal before it was one.)
- **`AliasRebindsOuter` is an error**: a frame inside a loop or map/fold body that binds a name already bound outside it makes a new name for one iteration, and the outer value never changes. One run's loop accumulator stayed at its first value with only a warning. Keep the value on the stack below the loop.
- **The `bitread` lexicon**: a bit reader over a file or a Bytes, least significant bit first (DEFLATE, gzip, zlib, PNG): `br_from_file`, `br_from_bytes`, `br_get`, `br_peek`, `br_drop`, `br_align`, `br_bytes`, `br_over`, `br_at_end`, `br_pos`, `br_rev`. Every gzip run so far wrote one by hand, and several of their bugs were in it.
- **`--edit` adds a new word after the file's last definition**, so top-level code such as `main` stays at the end; it was appended after it.
- **`--check-only` and `--words` take several files**, each under a `== FILE` line, failing if any is rejected; `--check-only src/*.sg` used to check only the last file, silently.
- **Documentation**: the README starts with where to start; the cheat sheet names `print_float`/`float_to_str`, `--profile` and the record read-modify-write idiom; the tool reference no longer lists the edit commands removed in v1.85.

## What changed in v1.89

**Typed numbers** (decision D3). This release breaks every program that tags its numbers `Scalar`; retag them.

- **Two kinds of number: `Int` and `Float`.** `3` is an Int and `3.0` a Float (a point or an exponent makes a Float). Tag each number in a signature with its kind: indexes, counts, sizes, codes and flags are Ints, measurements are Floats. `Scalar` remains as "either kind", for a word that takes both (`print_float`, `abs`); an Int or a Float fits a Scalar parameter, but a Scalar does not fit an Int or a Float one.
- **One kind per operation, checked when the program is compiled.** `+ - * / min max` and the comparisons take two numbers of one kind; an Int with a Float is a TypeError that says what to write (`x 2.0 *` for a Float x, or `to_float`). `7 2 /` is the Int 3 and `7.0 2.0 /` the Float 3.5. The remainder `\`, the bit words, every index, count and loop bound, and the flags of `and`, `or`, `not` and test words are Ints. A Float in any of those places, a Float left as a result declared Int, and an Int passed for a Float are TypeErrors; before, a float index or a float in `\` stopped the program at run time, and an int where a float was meant divided as an int without a word.
- **The library, manifest and primitives say which kind**: `floats_get` gives a Float, `bytes_get` and `len` an Int, `sqrt`, `exp`, `log`, `pow` and `rand` a Float, `to_int` and `floor` an Int. A heap cell (`hread`) or a Block element keeps no kind the checker can see, so it fits either and is checked when the program runs.
- **Top-level code is type-checked** like a word's body; it was not before.
- **`--stack`** shows Int and Float, and a value a loop changes as Unknown.
- **Docs:** the spec (section 1, Numbers), skill guide section 5, cheat sheet and examples are retagged. The benchmark calibration program is retagged and compiles to the same C as before.

## What changed in v1.88

From the gzip run on the pi harness. **One breaking change**: a name with two meanings is now an error.

- **`AliasShadowsWord` and `ParamNamedLikeWord` are errors**, no longer warnings: a frame alias spelled like one of the program's words, or an input named like a word that the body calls, gave one name two meanings, and the warning came only after ACCEPT (one run's `-v` printed nothing because an input named `out` called its `#out` word). Rename the alias or the input.
- **A runtime fault exits with status 70** (EX_SOFTWARE): an index out of range, a stale Ptr, a stack underflow, a float where an integer is needed. A program's own stop, `abort` or `1 exit`, keeps status 1, so a script or a test can tell bad input from a bug.
- **Stop tests**: a `#test_` word that begins `"msg" expect_stop` (util) runs alone under `--test` and passes when the program stops with msg in its error output, so a word that rejects bad input and exits is tested with the others.
- **An ArityMismatch with values left over lists them with the line that pushed each**: "At the end the stack holds ( z:Z from line 9, Scalar from line 10 ) and the signature gives ( b:Scalar ): 1 of these is left over".
- **`-o` makes the directory** it writes into, instead of failing in the linker after ACCEPT.
- **Documentation:** the skill guide has a worked example of a state record threaded through small words (section 2d), says to read another module's signatures with `--words` before calling into it, and states that `[times|` takes one bound and `[for|` two and how test checks combine with `and`.

## What changed in v1.87

Fixes and one small breaking change from the benchmark round on v1.85.

- **`bytes_be32` and `bytes_le32` are unsigned**: `ff ff ff ff` reads as 4294967295, not -1, so a value goes into a bit buffer or a length without masking. For a signed 32-bit field, subtract 4294967296 when the value is at least 2147483648.
- **The specification no longer says `/` truncates.** Integer `/` has rounded down since v1.83 (`-7 2 /` is -4), as the cheat sheet and `--lookup` said; one sentence of the spec still described the old rule.
- **`--test` names a test that ends the program** (with `exit`, `abort` or a fatal error) and lists the tests that did not run; before, the run stopped with no FAIL line.
- **`--show NAME MAIN`** also finds a word in the modules MAIN loads, and says which file it came from.
- **The cheat sheet's costly mistakes** now include memory that only grows, with `region [ ]` as the fix.

## What changed in v1.86

Fixes from the first benchmark runs on v1.85. The language is unchanged.

- **`--test` of a module in a `use` cycle** loaded the module twice and failed with a DuplicateWordError naming its own definition, while the program built fine. The test build now loads it once.
- **`move` in an `--edit` script** adds only the `use` lines the moved word needs, below the file's header comment, refuses a move that would make two modules use each other (and says why), and takes the module by its file name or by a path from the current directory.
- **Editing documentation:** the everyday edit is `--edit FILE` with one definition on stdin, FILE being the module you are working on; the skill guide, cheat sheet and rules lead with it.
- **Documentation:** the label exemption (a type no other parameter has) is in the cheat sheet; record initial values per field type (`nil` only for a Block; a Floats, Vec or Dict field takes a constructor word); there is no `if`; redirected stdout is buffered; enum members are always prefixed and may not be named `name`, `count`, `of` or `raw`.

## What changed in v1.85

Tooling. **The edit commands changed**: every change to source is now one checked script.

- **`scroogec_fast --edit MAIN.sg < script`** applies a list of steps to the program and its modules, then checks the result once and undoes everything if the program would be rejected. A step is a definition (`#name ... end`, replacing the word of that name wherever it is, or added; a private `_name` only in the file being edited), `delete NAME`, `rename OLD NEW`, `move NAME FILE` or `into FILE` (where new definitions go). A rename, the definitions it touches and a move can be one edit. `--replace`, `--replace-all`, `--insert-before`, `--insert-after`, `--delete`, `--rename` and `--move` are gone; each says to use `--edit`. `--words`, `--show` and `--fmt` read and re-indent as before.
- **`--test --deep MAIN.sg`** runs the `#test_` words of the program and of every module it loads, one file at a time, with a summary; the exit status is 1 if any failed.
- **`--stack WORD FILE`** now also shows the lines inside a cond's branches and a loop's body, each with the stack as it is there.

## What changed in v1.84

Strings, text and I/O. Four library words that were other names for primitives are gone; everything else is new.

- **A string builder** in `strings`: `256 strbuf_new -> [ b ]`, then `b "x=" strbuf_add`, `b n strbuf_add_int`, `b x 2 strbuf_add_float`, `b ch strbuf_add_char`, and at the end `b strbuf_to_str` or `f_stdout b strbuf_write` (one write call). It grows by doubling in one Bytes, instead of copying a Block on every cons.
- **Formatting:** `s width str_pad_left` / `str_pad_right` (spaces), `n int_to_hex`.
- **Parsing:** `chars start count str_to_float` gives the number and an ok flag (digits, sign, point and exponent only), and `s ch str_split` gives the pieces between separators, empty ones included.
- **`fh a freadline_into`** reads the next line into a Bytes you reuse: its length, or -1 at the end of input. No Block per line.
- **`>=` and `<=` are primitives**, so a comparison no longer needs `use "util"`.
- **Removed, one form each:** `length` (use `len`), `nth` (`block_get`), `f_read_line` (`freadline`) and `f_write_str` (`fh s fwrite`, which gives the count written).

## What changed in v1.83

The last places where the language had two forms, or an exception to a rule, are gone (decisions D4, D8, D9 and D12, and the access spellings, all following the rule that one checked form is better than a choice). **This breaks programs**; each change is a compile error or a different result, listed here:

- **A frame's body is never bracketed.** `-> [ x ] [ body ]` and `-> [ x ] body` meant the same, and the bracket made `-> [ x ] [ 1 2 3 ]` a trap. Now the body is always the rest of the block, and `-> [ x ] [ 1 2 3 ]` binds x and then pushes the Block [ 1 2 3 ]. Remove the bracket pair after a frame's names.
- **A range is a start and a count everywhere:** `b start count block_slice`, `chars start count str_to_int`, `p start count v hloop_fill` and `hloop_add` (they took start and stop).
- **Block access has one spelling:** `b i block_get` and `b i v block_set`. The eleven other spellings (`at`, `array_at`, `list_get`, `record_set`, ...) are a ParseError that names the one to use.
- **`/` rounds down for integers**, as `\` always did, so `a = b*(a/b) + a\b` holds for every sign: `-7 2 /` is -4 (it was -3). Floats are unchanged.
- **`to`, `fill`, `roll` and `pk` are ordinary names.** They were reserved for words that never existed.

## What changed in v1.82

Memory regions. Nothing breaks except a word named `region`, which is now reserved.

- **`region [ body ]`** is an `hmark`, the body and the matching `hrelease` as one statement: everything the body allocates is released when it ends, so a per-query or per-file region cannot be left unbalanced. The body leaves the stack as it found it.
- **The checker rejects what would escape** (`RegionEscape`): storing a value allocated inside the region into a container that existed before it, with `hwrite`, `hfill`, a record setter, `vec_push`, `vec_set`, `dict_set` or the other library setters. A word of the program that returns a new allocation counts as allocating. This is the bug both SQL runs hit (a buffer freed by the next file's region, a Vec grown inside a region).
- **A Ptr used after its region says where.** The fatal error names where the allocation was made (the word and line, and the user word that called a library word such as `vec_new`) and which `hrelease` released it, even when the slot already holds a newer allocation.

## What changed in v1.81

Control flow. Nothing breaks except a word named `until` or `while`, which are now reserved (none of the benchmark programs had one).

- **Stopping a loop early** (as in Common Lisp's `loop`): `until [ c ]` or `while [ c ]` as the first thing in a `times`/`for` body ends the loop before a trip. The test sees the index and the names in scope, and may read a value the loop carries: `0 100 [times| i | until [ dup 20 > ] i + ]`.
- **Search:** `n [find| i | c ]` leaves the first i whose c is true, or -1, and stops there: `v vec_len [find| i | v i vec_get k = ]`.
- **Words calling each other in tail position run as a loop**, like a word calling itself: a two- or three-word state machine runs ten million trips without the 65,536-call limit. `MutualRecursion` now warns only about a cycle through a word without inputs, which still nests a call each trip.
- **`-> [ x ] [ 1 2 3 ]`** (a data literal right after a frame, which is read as the frame's body) gets the hint "write `[ [ 1 2 3 ] ]` or put the literal before the frame" wherever it is in the word, not only at its end.

## What changed in v1.80

One argument order for the whole language. **This breaks programs that store, add or write with the value first**; each call in the old order is a TypeError that says to check the order.

- **The container comes first, then any index or range, and the value last**, in every word that stores into, adds to or writes to something:

  | word | v1.79 | v1.80 |
  |---|---|---|
  | `hwrite` | `v p i hwrite` | `p i v hwrite` |
  | `hfill` | `v p start count hfill` | `p start count v hfill` |
  | `cons` | `x b cons` | `b x cons` |
  | `fputc`, `fwrite` | `ch fh fputc` | `fh ch fputc` |
  | `bytes_read`, `bytes_write` | `a start count fh` | `fh a start count` |
  | `lst_set`, `lst_push`, `lst_try_push`, `map_set`, `arr_set`, `rec_set` | value first | `p i v`, `p v`, `m k v` |
  | `f_write_str`, `f_write_line`, `f_write_file`, `f_append_file` | `str fh`, `str path` | `fh str`, `path str` |
  | `vec_axpy`, `vec_scale` | `g` first | `g` last, as `floats_axpy` and `floats_scale` |

  The compact arrays (`floats_set`), `vec`, `dict`, records and the file reads already worked this way, so no word takes the value first any more. The idiom `x swap cons` is now `x cons`.
- `--lookup` and the spec show the new signatures; `--explain TypeError` shows a call in the old order and its fix.

## What changed in v1.79

Records are typed, and every field states its starting value. **This breaks programs that use `#record`**; each change below is a compile error that says what to write.

- **Each field is `name Type count init`.** `Name_new` stores the initial value in every cell of the field, so nothing starts as an unexpected 0 (a Block field left at 0 crashed two benchmark runs). The value is one token, checked against the field's type: a number, a string, `nil`, `hnull`, an enum member, or a word that makes the value: `#record Node kind Shape 1 Shape_leaf kids Vec 1 mkvec next Node 1 hnull end`.
- **A record is its own type.** `Node_new` leaves a `Node`, not a `Ptr`. Write `n:Node` in signatures. A Node passed where another record or a raw `Ptr` is expected is a TypeError. A field can hold the record's own type (`next Node 1 hnull`). `Node_raw` gives the Ptr for `hread`, `hmove` and the other raw heap words, and `Node_of` turns a Ptr back into a Node.
- **Setters take the record first**, as the library's words do: `n Shape_branch Node_kind_set`, or `g i 5 Grid_cells_set` for a field with a count above 1. Before, the value came first.

## What changed in v1.78

Faster builds. The language is unchanged.

- **Builds of large programs take a third less time.** A 4,000-line SQL engine builds in 12.3 s instead of 19.5 s; the QMNIST programs' C compiles in about 4 s instead of 9-10. Programs run as fast as before or faster, measured by the new performance gate.
- **How:**
  - A word is compiled in place everywhere it runs repeatedly: in loops, in recursive words, and in the words they call.
  - In straight-line code, only tiny words and words called from one place are compiled in place; other calls there are ordinary C calls.
  - Unused stack wrappers are no longer compiled.
- **`--profile`** keeps every word separate, and its table also lists a word that was running when the program was stopped.

## What changed in v1.77

Fast numeric kernels, one checker hole closed, and stricter integer operations. A program changes only if it used the new names, passed floats to the bit operations, or had a body that takes more values than its inputs.

- **Kernels over compact arrays**, written in C and vectorised:
  - `floats_dot`, `floats_axpy` (y += g·x), `floats_add`, `floats_mul`, `floats_scale`, `floats_sum`, `floats_max`, `floats_argmax`, and `floats_from_bytes` (pixels to floats);
  - `ints_sum`, `ints_max`, `ints_argmax`;
  - `bytes_be32`/`bytes_le32` (signed) and `bytes_be16`/`bytes_le16` (unsigned), for binary headers.

  Every range is checked. A QMNIST trainer whose loops were rewritten with them ran 2.8 times faster (22,000 against 7,900 images/s).
- **A word whose body takes more values than its inputs is rejected**, even when its net effect balances: `test_images dir -> [ ti ]` used to pass the check and stop at run time with Stack underflow. The message names the call where the stack runs out.
- **The bit operations check that their operands are integers.** Until now a float's raw bits were silently used: `2.5 1 bitand` gave 0. They now stop and name the float, and so does `\`.
- **`ArgumentOrder` warns only when two arguments are swapped**, not when a name merely equals another parameter's (a loop index `v` stored with `hwrite`).

## What changed in v1.76

- The `ArgumentOrder` warning no longer fires for commutative primitives (`+`, `*`, `=`, `!=`, `and`, `or`, `bitand`, `bitor`, `bitxor`, `min` and `max`). Swapped operands of these mean the same thing. `b a -` still warns.

## What changed in v1.75

Faster test builds and fixes from the fourth SQL benchmark run. The language is unchanged.

- **`--test` builds unoptimised** (`-O0`) unless given an optimisation level. A test run of a large module takes seconds instead of half a minute.
- **A program no longer compiles the `#test_` words of the modules it uses.** A module's tests no longer need their dependencies imported by the program, and whole-program builds are smaller and faster.
- **Edits** (`--replace`, `--replace-all`) know the types the file declares, so a `#record` with an `#enum` field can be edited.
- **`--words`** counts a word that takes word parameters the way LargeWord does.
- **`--lookup`** of a reserved name that is not a word (`fill`) says it is reserved.
- **Docs:**
  - `vec_sort` and `hsort` stop on a Ptr value, `hnull` included.
  - A new record's fields are 0, so a Block field needs `nil` in its constructor.
  - A range is a start and a count everywhere except `block_slice`.

## What changed in v1.74

Refactoring that cannot leave a program worse. The language is unchanged.

- **Every edit is checked.** `--replace`, `--insert-before`, `--insert-after` and `--delete`, and the new commands below, check the result.
  - What is checked: the edited files, or the whole program with `--program main.sg`.
  - If a file that was accepted would now be rejected, every file is restored and the errors are printed.
  - `--no-check` turns this off.
- **`--replace-all FILE`** replaces, or adds, several words given on stdin, as one edit.
- **`--rename OLD NEW MAIN`** renames a word's definition, its calls and its `'OLD` references across the program and its modules. Strings and comments are left alone, and a private `_word` is renamed only in its own module. It refuses a name that is taken or reserved, and a name that is also a local name somewhere.
- **`--move NAME FROM TO`** moves a word into a module. It adds the `use` lines the word needs, makes FROM `use` TO when FROM still calls the word, and refuses while the word's callees stay behind.

## What changed in v1.73

Records as values. Every program in this project's corpus that compiled under v1.72 still compiles, with the same output. A word named `struct` is still a word.

- **`#struct Pt x Scalar y Scalar end`** declares an immutable value of its own type, stored as a Block at run time.
  - It generates `Pt_make`, whose inputs are the field names, so a call can be labelled: `1 :x 2 :y Pt_make`.
  - Each field gets a getter (`p Pt_x`) and an update that returns a new value and leaves the old one as it was (`p 5 Pt_with_x`).
  - `=` and sorting compare field by field, `to_str` writes the whole value, and a struct can be a `Dict` key.
  - A `#record` remains the mutable heap layout.
- **`dict` keys** may now be any Block: a key's nested strings and floats are hashed too.
- **Labels:** a word's declared result name counts as a check when it matches, and no longer draws a false `ArgumentOrder` warning when it does not.

## What changed in v1.72

Compact arrays. The new primitive names are reserved, so a word or frame of the same name is now rejected; no program in the corpus had one. Apart from that, every program in this project's corpus that compiled under v1.71 still compiles, with the same output.

- **Three new types: `Bytes`, `Ints` and `Floats`.** Each is an array of raw elements: 1, 8 and 8 bytes each, where a heap cell takes 16.
  - Words for each kind: `_new`, `_len`, `_get`, `_set`, `_fill` and `_move` (`n floats_new`, `a i floats_get`, `a i x floats_set`).
  - More words: `bytes_read` and `bytes_write` for streaming a file, `bytes_to_block` and `bytes_from_block`, and `ints_sort` and `floats_sort`.
  - Every index and value is checked, and an error names the word.
  - In a counted loop, access is hoisted as `hread` is, and is faster than `hread`.
- **Labels:** an argument whose parameter type no other parameter of the call has (the one Ptr, Bytes or Dict among Scalars) needs no label, because a swap there is a TypeError already.

## What changed in v1.71

Argument labels, against arguments that type-check but are in the wrong order. **This release breaks code:** a call with 4 or more inputs must now name every argument (`--labels-required 0` turns that off).

- **`x :name`** after a value says which parameter it is for: `5 :v p :p 0 :i hwrite`. The checker compares it with the callee's parameter names, and nothing is reordered.
  - Labels are optional and may be partial, and they cost nothing at run time.
  - A label that names another parameter is an `ArgumentLabel` error, which shows what the word takes beside what was passed.
- **Names count as labels.** An argument passed by a frame name, an input name or a word's declared result name equal to the parameter's name is checked without a label: `fh p start count fread_into`.
  - Name a step word's results like its inputs, and the loop's recursive call is checked too.
  - Names in each other's places (`b a sub` for `sub ( a b )`) draw the warning `ArgumentOrder`.
- **`--labels-required N`** (default 4): a call with N or more inputs must have every argument labelled or passed by a matching name. 0 makes labels optional everywhere.
- **`--unchecked-calls FILE`** lists the calls whose arguments are neither labelled nor named.
- **The library, the examples and the documents conform.** Step words in the library now name their results like their inputs (`val2:Scalar` became `val:Scalar`).

## What changed in v1.70

Documents to learn from. Every program in this project's corpus that compiled under v1.69 still compiles, with the same output.

- **`spec/scrooge_cheatsheet.md`** is the language, the library and the tools on one screen, ending with a program that runs (a gate builds it). Read it first.
- **Implicit entry frames everywhere.** The library, the examples and the code in the spec and the skill guide now let a word's inputs bind themselves (`#avg ( s:Scalar n:Scalar -- m:Scalar ) s to_float n / end`). They no longer begin bodies with `-> [ s n ] [ ... ]`, which earlier runs copied into 98 of 141 words.
  - The rewrite was mechanical, and the generated C differs only in line numbers.
  - A gate keeps the old style from coming back.
- **A `#record` field named `size` or `new`** is now rejected with a message that names the clash with the record's own `_size`/`_new` word. Before, it was a confusing DuplicateWordError.

## What changed in v1.69

Looking things up, instead of probing. In earlier runs, about half of all compiler calls were probe programs.

- **`--lookup NAME [FILE]`** shows a name's signature and description. It knows primitives, library words (and the lexicon to `use`), a lexicon's types (with the words that take them), constructs (`--lookup fold`), and, given your file, your own words with their comments, plus the words a declaration generates. A name it does not know gets a list of similar names.
- **`--apropos TERMS...`** lists every word whose name or description contains all the terms.
- **`--explain CLASS`** gives the rule behind an error or warning class, with a wrong example and the corrected one. A gate compiles every example, so they stay true. A rejection now ends with a pointer to it.
- **`--stack WORD FILE`** prints the stack at the end of each line of a word: names and types, the depth relative to the entry, and what each frame binds.
- **An input named like a primitive or reserved word** that the body mentions (`#f ( len:Scalar -- ) len print_int end`) is now a ReservedWordIdentifierError. The mention was the primitive, not the input.

## What changed in v1.68

Batteries: a growable vector, a hash map, sorting with your own order, and text for any value. A word or frame name `to_str` is now rejected, because `to_str` is a new primitive. Apart from that, every program in this project's corpus that compiled under v1.67 still compiles, with the same output.

- **`to_str ( v -- s )`** writes any value as text: `42`, `3.0`, `[ 1 [ 2 3 ] ]`, `[ 104 105 ] { "hi" }` and `Ptr#3(10 cells)`. Use it for messages and tests.
- **`use "vec"`** adds `Vec`, a growable vector of any values. It is its own type, every word takes the container first, and indexes are checked.
  - Words: `vec_new`, `vec_push`, `vec_get`, `vec_set`, `vec_len`, `vec_pop`, `vec_last`, `vec_clear`, `vec_reserve`, `vec_data`, `vec_from_block`, `vec_to_block`, `vec_sort`.
  - Sorting with a word you pass: `v 'by_age vec_sort_by`, and `p off n 'by_age sort_by` for heap cells. Both are stable merge sorts; the comparator word is compiled into the loop.
- **`use "dict"`** adds `Dict`, a hash map from integer or string keys to any values: `dict_new`, `dict_set`, `dict_get`, `dict_find`, `dict_get_or`, `dict_has`, `dict_del`, `dict_add`, `dict_len`, `dict_keys`, and `dict_slot` for visiting every entry.
- **Library words can take word parameters.** The checker reads their bodies from the lexicon. A message about an instance names the lexicon file and its line.

## What changed in v1.67

Library lexicons can declare types. Every program in this project's corpus that compiled under v1.66 still compiles, with the same output.

- **A lexicon's `#type` and `#enum`** reach every program that uses the lexicon. Such a program can name the types in its own signatures and record fields, but cannot declare a type of the same name.
  - If a type is used without its `use` line, the error names the lexicon to add.
  - `library/manifest.sm` and spec section 8 list each lexicon's types and the words they generate. The manifest generator gets them from the compiler, with the new `scroogec_fast --declarations FILE`.
- **`map`'s handle is now an `IntMap`.** This change can break code: a word that takes a map must declare `m:IntMap`, not `m:Ptr`. A map passed where a Ptr or a list is expected, or the reverse, is a TypeError. The message says to declare the type where the value comes from.
- **`--words`** shows `#type` and `#enum` declarations and the words they generate.

## What changed in v1.66

Distinct types and enums, so that a code is not a number. This change only adds: every program that compiled under v1.65 still compiles, with the same output (a word named `type` or `enum` is still a word).

- **`#enum Kw select from where union end`** declares the type `Kw` and generates:
  - a word for each member, `Kw_select` .. `Kw_union`, giving the codes 0 .. 3;
  - `Kw_count`;
  - `Kw_name ( k:Kw -- s:Block )`, the member's name, for messages;
  - `Kw_of` and `Kw_raw`, to convert from and to the number. An enum's `Kw_of` stops on a number that is not one of its codes.
- **`#type Row Scalar end`** declares a type that is a Scalar (or a Ptr, Block or File) at run time but its own type to the checker. It generates `Row_of` and `Row_raw`.
- **The checker:**
  - Values of one distinct type compare with each other (`=`, `!=`, `<`, `>`, `min`, `max`).
  - These are TypeErrors, each with a hint naming the fix:
    - comparing a code with a plain number: the SQL runs' bug, where keyword 118 matched the literal 118;
    - arithmetic on a code;
    - a code passed where a number is expected, or the reverse;
    - a word whose declared result type does not match what its body leaves.
- **Cost:** both are erased; they cost nothing at run time. Use them as tags in signatures, record fields and word parameters.

## What changed in v1.65

Errors are reported at the call. Only messages change: every program that compiled under v1.64 still compiles, with the same output.

- **Where the stack runs out**, an ArityMismatch names the call, the inputs it takes, the values it found (named when they come from the word's inputs) and the missing ones: "The stack runs out at `pa` (line 6), which takes 3 values ( label:Block v:Scalar n:Scalar ) and finds 2 ( v:Scalar n:Scalar ): the missing one is the deepest, ( label:Block )". Top-level code gets the same message.
- **A TypeError at a call** is one error per call. It names each parameter that does not match (primitives included: "'hwrite' parameter 'p' expects Ptr but got Scalar"), shows what the callee takes beside what the top of the stack holds, and, when the right kinds of values are there in another order, says "check the order of the arguments".

## What changed in v1.64

Every program in this project's corpus that compiled under v1.63 still compiles, with the same output. A word named `fflush` is now rejected (it is a new primitive).

- **`fflush ( fh -- ok )`** writes out buffered output now: redirected stdout is block-buffered, so a long run's progress lines on stdout stayed invisible until the end.
- **`--test` stops a test that never ends**, after 600 s by default (`--test-timeout N`), keeping the PASS/FAIL lines already printed, and reports the timeout as a failure.
- **Clearer messages.** An input name that is unbound because the body begins with its own frame says so and shows the frame to write; `LargeWord` names its limit (60 tokens or 3 levels) plainly; `--words` marks a word over 60 tokens.
- **Docs.** A record field's offset word takes no record (`Tab_cols_off`, not `t Tab_cols_off`); `hsort` stops on a row holding a Ptr, `hnull` included; each module must `use` the lexicons it calls (a whole-program build is more lenient than checking the module alone); progress output and `fflush`.

## What changed in v1.63

Every program in this project's corpus that compiled under v1.62 still compiles, with the same output.

- **Hex and binary literals**: `0xEDB88320`, `0x1f`, `0b1011`, `-0x10`, up to 64 bits.
- **Top-level code is arity-checked from an empty stack**: a top-level call with too few arguments is rejected with the line, instead of stopping the program with `Fatal: Stack underflow`.
- **`--words` counts tokens exactly as `LargeWord` does**, so the small-word rule can be audited from its output.
- **Docs**: what a tail-recursive word does with its frames on each trip; `argc` under `--test`.

## What changed in v1.62: `when` is a statement

**Breaking:** `when` and `unless` are now statements, as in Common Lisp, and their value forms have their own names. A program that used `a when [ b ]` for a value is rejected with a message naming the replacement: write `a and_then [ b ]`. (`a unless [ b ]`, which was b when a is false, else 0, has no direct replacement; `a or_else [ b ]` is 1 when a is true, else b.) Words named `and_then` or `or_else` are now rejected (reserved). Every other program in the corpus compiles as before.

- **`x 0 < when [ "negative" str_print ]`** runs the body when the flag is true (`unless`: false) and leaves nothing; the body's net effect must be 0.
- **`a and_then [ b ]`** is b when a is true, else 0, and **`a or_else [ b ]`** is 1 when a is true, else b; b is evaluated only when needed. These are the short-circuit `and` and `or` (the words `and` and `or` evaluate both sides).

## What changed in v1.61: inputs are names

Every program in this project's corpus that compiled under v1.60 still compiles, with the same output.

- **A word's input names can be used directly.** `#sq ( x:Scalar -- y:Scalar ) x x * end` and `#dist2 ( x:Scalar y:Scalar -- d:Scalar ) x sq y sq + end` bind their inputs as if they began with `-> [ x ]` / `-> [ x y ]`. This applies when a body uses an input name that no frame binds; a body that binds its names itself, or works on the stack, means what it did. An input named like a word stays a call to the word (warning `ParamNamedLikeWord`).

## What changed in v1.60

Every program in this project's corpus that compiled under v1.59.1 still compiles, with the same output. A word named `fwrite_from` is now rejected (it is a new primitive).

- **`fwrite_from ( fh p start count -- written )`** writes heap cells as bytes in one call, the mirror of `fread_into`, so a program that streams output (a decompressor) need not call `fputc` per byte.
- **A `die` helper exempts its branch.** A cond branch ending in a call to a word whose body always ends in `abort` or `exit` is exempt from branch matching, like `abort` itself.
- **Fixes.** `--test` rejected any file with a comment over several lines; an editing command refused a snippet that passes a `'word` to a word of the file; `--words` counted a data literal element by element (it now counts one token, as `LargeWord` does).
- **Clearer error.** Numbers right after `-> [ names ]` are that frame's body, not a data literal; the ArityMismatch now says so.

## What changed in v1.59.1

- **A rejected word shows its alias warnings.** A frame alias spelled like a word (`-> [ lab nl ]` beside a `#nl` word) makes every later `nl` push the value instead of calling the word; the warning that says so was printed only after ACCEPT, so the ArityMismatch it explained came alone. It now comes with it.
- **`SimilarWords` warning**: words that are the same except for a call or two (`#safe_add`, `#safe_sub`, ... differing only in the operator) are named together, with the word parameter that would make them one.
- **Docs.** The skill guide says plainly that a small helper in a hot loop and a word parameter both cost nothing (both were believed otherwise), that a record getter consumes its Ptr, and that braces in comment text must pair; the spec's comment rule is corrected (braces need no surrounding spaces).

## What changed in v1.59: word parameters

Every program in this project's corpus that compiled under v1.58 still compiles, with the same output.

- **A word can take words as parameters**, so two words that differ in one step share their skeleton instead of copying it: `#each_cell ( p:Ptr n:Scalar step:Word(Ptr,Scalar--) -- ) -> [ p n step ] n [times| i | p i step ] end`, called as `p 3 'add_step each_cell`. The word passed must have the declared effect, checked at the call. Each distinct set of words passed compiles as an ordinary word (`each_cell<add_step>`), so it costs nothing and is checked and optimised like any other. There are no function values at run time.
- `examples/colstats/stats.sg` uses one: `st_min` and `st_max` share one loop, passed `'min` or `'max`.

## What changed in v1.58: small words

Programs are meant to be built from small words, each doing one job, combined into larger ones. This release removes the reasons not to.

Every program in this project's corpus that compiled under v1.57.2 still compiles, with the same output. A word named `expect`, `expect_eq` or `expect_near` in a program that uses `util` is now rejected (util has them).

- **Small words cost nothing.** A call to a non-recursive word of up to about 60 tokens (counting the small words it calls) is compiled as its body in place, and a counted loop that calls it keeps fast heap access. A two-read helper in a hot loop cost 3.7x the same code written inline; it now costs 1.2x. Error traces are unchanged: a word that calls others still appears in the word chain.
- **`--test FILE`** runs every `#test_name ( -- ok:Scalar )` word in a file and prints PASS/FAIL for each; `expect`, `expect_eq` and `expect_near` (util) say what failed. A module can carry its own tests.
- **Private words.** In a module, a word whose name starts with `_` is visible only in that file, so helpers do not collide across modules.
- **Size is visible.** `--words` lists each word's size in tokens, and the checker warns (`LargeWord`) about a word over 60 tokens or nested more than 3 deep.
- **Clearer arity errors.** An ArityMismatch names the line where the stack runs out, which is where a call got too few values.
- **Checker fix.** `rot` was typed as if it did nothing, so a correct call after `rot` could be rejected.
- **Docs.** The skill guide's section 1 is a workflow for writing, testing and combining small words, with flat frames (`-> [ x ]` needs no body bracket) and its one trap; `examples/colstats/` is a program written that way.

## What changed in v1.57.2

Every program in this project's corpus that compiled under v1.57.1 still compiles, with the same output. A program that uses `args` and defines its own `#arg_float_or` is now rejected (the lexicon has one); drop the local definition.

- **`use "../src/m"` works wherever Scrooge is installed.** With the Scrooge clone inside the working directory, a `use` with a path in it could resolve to the program's own module as if it were a library lexicon, and then none of its words were known. A name with a path is now always a module. A library file that the manifest does not list is an error that says so.
- **`--loops`** prints, for every counted loop, whether its heap accesses compile to one bounds check each (`fast access through p`) or which word call prevents it.
- **Loop, map and fold body errors show the stack depth at the end of each body line**, like the whole-word ArityMismatch.
- **`arg_float_or`** (args): a decimal command-line value, `-l 0.02`.
- **Docs.** The spec says which operand of `-`, `/` and `\` is which ("w lr v * -" is w - lr*v), and that `_set` copies a Block while `hwrite` and record setters write a heap cell in place.

## What changed in v1.57.1

An ArityMismatch for a word with an empty body says the body is empty (it printed an empty list of line depths).

## What changed in v1.57

Every program in this project's corpus that compiled under v1.56.3 still compiles, with the same output. A `use "numeric"` or `use "procinfo"` now loads the new library lexicons, and a module file named like any library lexicon is an error instead of being silently ignored.

- **Faster heap loops.** A counted loop (`[times| ]`, `[for| ]`) whose body calls no word checks each heap address it uses once, before the loop; each `hread`/`hwrite` inside is then one bounds check. Three numeric training programs run 20-35% faster, with identical results; errors are reported exactly as before.
- **`numeric` lexicon**: `vec_dot`, `vec_axpy`, `vec_add`, `vec_scale`, `vec_sum`, `vec_max`, `vec_argmax` over ranges of heap cells, and `vec_be32` / `vec_le32` for 32-bit integers in byte cells (binary file headers).
- **`procinfo` lexicon**: `proc_peak_kb` (peak resident memory, VmHWM), `proc_rss_kb`, `proc_status_kb`.

## What changed in v1.56.3

No program's behaviour changed; two error messages say more.

- **An unclosed `[` says where the `]` is probably missing.** The error named only the line of the outermost open bracket; it now uses the indentation to point at the `]` that closes the wrong bracket: `unterminated [ block (probably a ']' is missing before line 6, closing the '[' at line 4 ...)`.
- **A non-Ptr address says what it was**: `hwrite address must be a Ptr, got the integer 0 (a Ptr comes from hnew, a #record's _new, or a cell that holds one)`.

## What changed in v1.56.2

Every program in this project's corpus that compiled under v1.56.1 still compiles, with the same output. `print_int` of a float is now a fatal error (it printed the float with six decimals).

- **A loop that rebinds an outer name warns.** `0 -> [ s ] [ 5 [times| i | s i + -> [ s ] ] s ]` leaves s at 0, since the inner frame makes a new name for one iteration; the compiler now says so (`AliasRebindsOuter`), and the spec states the rule.
- **Clearer errors.** A name used after the block that bound it says where it was bound and why it is gone. A word named like one a `#record` generates names the record; `--words` lists the words each record generates.
- **Small things.** `--fmt --check` says `already formatted`; the skill guide says `use` takes a relative path (`use "../src/geo"`).

## What changed in v1.56.1

- **Faster float arithmetic.** `+`, `-` and `*` on two floats take a direct path: a multiply-add loop is 33% faster and a larger float-heavy program 9% faster, with identical results; integer code is unchanged.
- **A word's comment moves with it.** The comment lines directly above a `#name` line belong to the word: `--show` prints them, `--delete` removes them, `--insert-before` goes above them, and `--replace` replaces them when the new text brings its own comment.
- **Docs.** Each heap cell takes 16 bytes (spec Sec.5); the skill guide shows how to pack small values, and that `to_float` on a value reused in a hot loop speeds the loop up. The spec and skill guide titles now say v1.56.

## What changed in v1.56

Every program in this project's corpus that compiled under v1.55.2 still compiles, to the same output. A word or alias named `floor` is now rejected (it is a new primitive).

- **Real functions.** `exp`, `log`, `sqrt` and `pow`, reserved since early versions, are implemented: they take integers or floats and return floats (`2 10 pow` is 1024.0). `floor` rounds down to an integer (`-2.5 floor` is -3).
- **Random numbers.** `rand` is a pseudo-random float in [0, 1) (xorshift64*, 53 bits) and `s seed` restarts its sequence. A program that never calls `seed` gets the same numbers on every run.

## What changed in v1.55.2

`fold`/`map` over a value that is not a Block stop with a message (`str_print` of a number crashed); a crash prints the running words and keeps the program's output; `--profile` prints its table when a program is stopped by `timeout` or Ctrl-C; the spec states plainly that a frame's first name gets the deepest value.

## What changed in v1.55.1

`--no-ptr-check` leaves the stale-pointer check out of a build, for benchmark measurements of a program already tested with it on (about 7% faster in code made almost only of heap reads).

## What changed in v1.55

Every program in this project's corpus that compiled under v1.54 still compiles, to the same output. A word named `sort_cmp` is now rejected (it is a new primitive), and two things that silently went wrong now stop the program with a message: arithmetic or `<`/`>` on a Block, and a Ptr used after the `hrelease` of its region.

- **Unclosed comments and strings are errors.** An unclosed `{` used to turn the rest of its file, and every module loaded after it, into comment, and the program was accepted. Now each file is checked on its own and the error names the file, line and column.
- **Stale pointers are caught.** A Ptr used after its `hmark`/`hrelease` region was released (even after its slot was reused) is a fatal error that says so, instead of reading or writing someone else's allocation. This costs one comparison per `hread`/`hwrite` (about 7% in a program made almost only of heap reads, nothing measurable in a larger one).
- **Defined arithmetic.** Arithmetic on a non-number is a fatal error (it returned a garbage number); integer overflow wraps around; min-int `/ -1` no longer crashes. The spec now says exactly what `/` (truncates) and `\` (floored remainder) do.
- **`sort_cmp ( a b -- c )`** orders two values as `hsort` does: -1, 0 or 1, so two strings compare in byte order.
- **Killed programs keep their output.** A program stopped by `timeout` or Ctrl-C flushes what it has printed before it dies.

## What changed in v1.54

Every program in this project's corpus that compiled under v1.53.2 still compiles, to the same output. A word, parameter or alias named `when` or `unless` is now rejected (both are reserved).

- **Short-circuit forms.** `a when [ b ]` is the value of b when a is true, else 0, and b is not evaluated otherwise; `a unless [ b ]` is b when a is false, else 0. `b len 0 > when [ b 0 block_get x = ]` guards an access that `and` (which evaluates both sides) would perform anyway.
- **Hints and warnings.** `%` and `mod` point to `\`, and `&&`/`||` to `and`/`or`/`when`. A frame alias spelled like one of your own words gets a warning, since it hides the word.
- **Docs.** Every library word in `library/manifest.sm` now has a real description (17 had none, including the whole `array`, `list`, `record` and `map_make`). The spec says a fold's `from` takes any expression. The skill guide says to measure resident memory (`VmHWM`), not `VmPeak`.

## What changed in v1.53.2

Source-editing commands in the compiler, working on whole word definitions: `--words`, `--show`, `--replace`, `--insert-before`, `--insert-after`, `--delete` and `--fmt` (skill guide section 8b). New definitions are checked before anything is written. No language change.

## What changed in v1.53.1

Two fixes: a `fold` or `map` nested inside a `fold` body released its loop variables twice (a crash or corrupted data once v1.53 freed nested Blocks), and a fold's `from` expression was not checked (an unknown word there was accepted and then failed to build).

## What changed in v1.53

Every program in this project's corpus that compiled under v1.52 still compiles, to the same output. A word, parameter or alias named after one of the five new primitives (`exit`, `to_int`, `float_to_str`, `type_of`, `hnull`) is now rejected, and a `use` that names neither a library lexicon nor a file beside the program is now an error (it was ignored).

- **User modules.** `use "name"` loads your own name.sg from the program's directory when no library lexicon has that name. Modules load transitively and once each, and every error, warning, runtime word chain and `trace` names the module file and its own line.
- **No more nested-Block leak.** A Block now owns the Blocks inside it and frees them with itself. A program that keeps many rows built from pairs went from 4.0 GB to 197 MB; freeing that memory costs about 20% more time in such programs.
- **No allocation limit.** The heap allocation table grows on demand; `hnew` used to stop at 1,000,000 live allocations.
- **Build speed.** `-O0` to `-O3` choose gcc's optimisation level (default `-O3`); `-O0` builds a large program about ten times faster while developing it.
- **New primitives:** `exit ( code -- )`, `to_int ( x -- n )`, `float_to_str ( x decimals -- s )`, `type_of ( v -- t )`, `hnull ( -- p )`.
- **Sorting Blocks.** `hsort` and `block_sort` order strings (byte order) and rows (column by column) as well as numbers.
- **Checker.** Frames may bind 64 names (was 16); the mutual-recursion warning no longer fires on tree recursion such as an expression evaluator; a fold nested in a fold body now parses.
- **Docs.** Spec Sec.8 lists every library word with its signature. The skill guide explains how to learn Scrooge from its documents and small experiments, how to design top down and build bottom up in tested increments, and how to run long programs safely; it no longer suggests reading the generated C.

## What changed in v1.52.1

No compiler, library or specification behaviour changed. Old sample programs (early forks of a large application, and a hashing test) were removed from `check/corpus/` so that benchmarks written against this repository start from a clean slate.

## What changed in v1.52

Every program in this project's corpus that compiled under v1.51 still compiles, to the same output. Three things behave differently: a REJECT now exits with status 1 (it exited 0), a runtime fatal error is followed by the list of words that were running, and a negative shift count is a fatal error (it was undefined).

- **Counted loops.** `n [times| i | body ]` runs i = 0..n-1 and `lo hi [for| i | body ]` runs i = lo..hi-1. The body sees `i` and every name in scope, must leave the stack as deep as it found it, and threads accumulators left below the loop: `0 10 [times| i | i + ]` is 45. Loops nest, compile to C `for` loops, and run about twice as fast as the equivalent tail-recursive word (spec Sec.3, skill guide section 2c).
- **Safer builds.** A REJECT exits 1, and a build first removes any old binary at the output path, so a rejected build never leaves a stale program to be run by mistake.
- **All errors at once.** Type errors are reported in the same run as unknown-word and stack-effect errors.
- **Runtime errors say where.** A `Fatal:` message is followed by the running words, innermost first, each with its definition line (`in #report (defined line 2)`). `print_fixed` given a float now stops before printing anything.
- **Shifts are defined.** A count of 64 or more gives 0; a negative count is fatal; `bitshr` is documented as a logical shift.
- **Records.** Each field gets `Name_field_off ( -- n )`, its first cell, for `hmove`, `hfill` and `fread_into`.
- **Fixes.** `hread` truncated its offset to 32 bits (offset 2^32+1 read cell 1).
- **Faster.** Words that call no other word skip call tracking: two sudoku solvers run 5-13% faster.
- **Docs.** Words may be defined in any order (the old "define helpers before callers" rule was never enforced); the skill guide explains how stack effects add up; stale text about `block_sort`, `getenv` and the file primitives is fixed.

## What changed in v1.51

Every program in this project's corpus that compiled under v1.50 still compiles, to the same output. A word, parameter or alias named after one of the seven new primitives (`freadline`, `fread_into`, `fseek`, `ftell`, `trace`, `hmove`, `hfill`) is now rejected. Output to stdout is now buffered, so a program killed by a signal can lose output it had not yet flushed; normal exit, `abort` and runtime errors flush it.

- **Records.** `#record Name  field Type count ...  end` declares a heap layout and generates `Name_new`, `Name_size` and a typed getter and setter per field, with computed offsets (spec Sec.5). A word named `record` (`#record ( ... )`) is still an ordinary definition.
- **`--profile`** builds a program that prints each word's calls, self time and total time to stderr at exit.
- **Debugging.** `trace ( v -- )` prints a value of any type and its source line to stderr; `assert ( ok msg -- )` in `util.sg`; a debugging section in the skill guide, including how to read `--dump-c` output.
- **Clearer errors.** An unknown word that a lexicon defines names it (`'<=': it is defined in lexicon "util"; add: use "util"`), a parenthesis is explained, and the misleading ArityMismatch that followed an unknown word is gone. A definition named after a reserved word says so; a collision names the lexicon or primitive it collides with.
- **Warning for loops written as mutual recursion.** Words that call each other round a cycle of tail calls get a `WARNING MutualRecursion` on stderr after `ACCEPT`: only direct self-recursion runs as a loop, so such a cycle stops at 65,536 trips with `Fatal: Max frames exceeded`.
- **Faster output and input.** Printing no longer flushes on every call (5.8x faster). `freadline` reads a line in one pass, and `f_read_line` uses it (7x faster); `fread_into` reads bytes straight into heap cells; `fseek`/`ftell` reposition a file.
- **Bulk heap work.** `hmove` (overlap-safe cell copy) and `hfill`.
- **Fix.** `memory.sg`'s `h_find_val` failed with `Max frames exceeded` on allocations over 65,536 cells; it is now a single loop.

## What changed in v1.50

Every program in this project's corpus that compiled under v1.49 still compiles, to the same output. Nothing v1.49 accepted is rejected, except a word, parameter or alias named after one of the seven new primitives. One construct changes meaning: a string or data literal right after a frame's names (see Fixes).

- **Much faster generated code.** Word variables are C locals, words compile to C functions with parameters and returns, the stack is cached in C temporaries, values are 16 bytes, and the C is built with `-O3`. Call-heavy benchmark programs run many times faster (over 100x on the largest) with identical output; a sudoku solver's throughput rose 3.8x.
- **Faster checking.** The parser is linear in the number of frames in a block: checking a 1.2 MB generated program went from 280 s and 27 GB to 0.5 s.
- **New primitives (68):** `bitcount`, `bitctz`, `bitclz` (popcount and bit scans); `hsort` (sort heap cells in place, stable); `print_float ( x decimals -- )`; `getenv ( name -- value ok )`, read-only; `block_slice`.
- **Library:** `block_sort` is O(n log n) (it was an O(n^2) insertion sort); `length` is O(1); `bs_count`/`bs_first` use the bit primitives; `print_fixed` and `int_to_str_pad` in `strings.sg`; `f_expand_home` in `file.sg`; `arg_flag`, `arg_value_or`, `arg_int_or` in `args.sg`.
- **Fixes.** A string literal right after a frame's names is a value, not the frame's body. Writing over a Block held in a heap cell, or releasing a heap region holding Blocks, no longer leaks. `ArityMismatch` shows the stack depth at the end of each line of the word. The spec says what is true: a frame's body bracket is optional, and code blocks nest freely.
- **Docs.** `.agents/rules/scrooge_rules.md` is current (it described v1.41). Old corpus files now live in `check/corpus/historical/`, labelled as not showing current style.

## What changed in v1.49

Every program in this project's corpus that compiled under v1.48 still compiles, to the same behaviour. Two differences are visible:

- Programs no longer print a trailing `STACK: []` (see `--debug-stack` below).
- Three things v1.48 accepted are now rejected: a shuffler name (`dup`, `drop`, `swap`, `rot`, `over`) used as a frame alias, which silently shadowed the primitive; a word or alias named `clock_ns`, now a primitive; and a last definition with no `end`, which silently swallowed the call to `main`.

The rest:

- **`cond` is easier to write.** The closing `?` is optional (`flag cond [ t ] else [ f ]` is complete), and the else-branch may be omitted (`flag cond [ t ]` means `else [ ]`). Old code with `?` and `else [ ]` is unchanged.
- **Better errors.** `cond` parse errors give a line and column and name the cond they mean; a stray `?`, `else` or `end`, or a definition missing its `end`, is reported where it stands. The checker now also checks top-level code, and reports every error, in source order, each once (it stopped at 10, in arbitrary order).
- **`clock_ns ( -- ns:Scalar )`**, a monotonic clock primitive (61 primitives).
- **`library/manifest.sm` lists every primitive** as a typed `prim` line, checked against the compiler.
- **One reserved-word list.** The compiler, spec Sec.10 and the skill guide now agree; `dup drop swap rot over` can no longer be used as frame aliases. `pk`/`roll` are no longer shown as callable (they are reserved but not implemented).
- **`--debug-stack`** restores the old trailing `STACK: [...]` line, now off by default.

This repository contains the Scrooge static compiler, standard library, language specifications, automated test harness, and benchmark suite.

---

---

## How each release is verified (gates in the development repository)

These gates run in the development repository, which holds the compiler source; they are listed here as a record of what every release is verified against. They cannot be run from this repository, which contains the prebuilt compiler, the library, the specification and the corpus.

Execute the standard automated test harness to verify compiler correctness, inter-macro type validation, decimal float support, signed string formatting, and manifest integrity:

Run in the development repository: `python3 scratch/test_gates_a_j.py`.

### Test Gate Coverage
- **Gate A**: Heuristic eradication (`Block` parameter named `src` PASSES).
- **Gate B**: Positional signature rejection (`Ptr` with `at` REJECTED statically).
- **Gate C**: Tagged signature rejection (`data:Ptr` with `at` REJECTED statically).
- **Gate D**: Arity mismatch guard (Frame vs signature input mismatch REJECTED).
- **Gate E**: Local provenance rejection (`hnew -> [ p ] p 0 at` REJECTED statically).
- **Gate F**: Local block provenance acceptance (`nil -> [ b ] b 0 at` PASSES).
- **Gate G1**: Call-site macro parameter order swap (Passing `Block` to tagged `Ptr` REJECTED statically).
- **Gate G2**: Correct call-site macro parameter order (PASSES).
- **Gate G3**: Library call-site type checking at parity with local (a library word called with swapped arguments must be rejected with the *same number* of `TypeError`s as an identically-shaped local word -- guards against `manifest.sm` losing its type tags again).
- **Gate H**: Bare decimal float literal compilation & execution (`3.14` PASSES).
- **Gate I**: Signed string formatting (`int_to_str` on `-42` outputs `"-42"` PASSES).
- **Gate J**: Library manifest + spec §8 100% synchronization check (PASSES).

### File I/O Gate (Gate K)

File I/O has its own harness, covering the static guarantees the `File` type provides, the runtime behaviour of all six file primitives and every public word in `library/file.sg`, and a memory regression test for Bug 17:

Run in the development repository: `python3 scratch/test_gates_file_io.py`.

- **Gate K1-K4**: Static rejection of `File` misuse (arithmetic, `hread`, `_at`, swapped `fputc` arguments).
- **Gate K5**: Whole-file read/write round trip, byte for byte.
- **Gate K6**: Line-at-a-time round trip, empty lines preserved.
- **Gate K7**: `stdin` to `stdout` copy through `f_stdin`/`f_stdout`.
- **Gate K8**: Every partial outcome reported through a flag, never a crash (missing file, append, closing a standard stream, double close).
- **Gate K9**: `fread` partial/short/at-EOF results and `fwrite`'s written count.
- **Gate K10**: `--selftest` primitive-surface exhaustiveness across both backends.
- **Gate K11**: Bug 17 regression -- a chained-frame tail-recursive accumulator stays flat in memory under a 256MB cap.

### Command-Line Argument Gate (Gate O)

Run in the development repository: `python3 scratch/test_gates_args.py`.

Covers the static guarantees (`argv`'s index must be a `Scalar`; its result is a `Block`, not a `Scalar` or a `File`), the C indexing `argc`/`argv` promise (`argc == 1` with no arguments, `argv[0]` is the program as invoked), arguments preserved verbatim including spaces and an empty one, out-of-range in both directions giving `ok=0`, the **present-but-empty** case that must give `ok=1` rather than `ok=0`, and every public word in `library/args.sg`.

### Corpus Gate (Gate N)

Every file in `check/corpus/passing/` must actually pass the checker:

Run in the development repository: `python3 scratch/test_gates_corpus.py`.

The directory name is a claim, and for four of its seven files it was false -- three obsolete pre-lexicon programs plus one program with a redundant local `#pair`, all rejected under v1.48's `DuplicateWordError` rules and all left behind by the v1.48 upgrade. The obsolete programs were moved out of the gated directory.

### Lexicon Gate (Gate M)

Every standard-library lexicon must pass the checker standalone:

Run in the development repository: `python3 scratch/test_gates_lexicon.py`.

Library source is concatenated into a program for *codegen* but never reaches `checkSource` -- `reservedWordPass`, `checkNesting`, the Track 1 arity analyzer and Track 2 all see only the user's file, with lexicon words supplied as pre-typed externs from `manifest.sm`. So `library/*.sg` was the one place in the tree where "code either passes the checker or is rejected" did not hold. Running each lexicon as a top-level source file puts library code under the same rules as everything else; all nine pass.

### Refcount Leak Gate (Gate L)

Per-primitive refcount leak gates, one probe per op:

Run in the development repository: `python3 scratch/test_gates_leak.py`.

The contract each probe enforces: a value popped off the stack carries a reference, and the op that popped it must **return** it, **store** it into a structure, or **release** it. An op doing none of the three leaks permanently, in proportion to its call count. Every probe allocates a *fresh* Block each iteration and asserts peak RSS is flat across a 16x range of iteration counts -- the freshness matters, since leaking a reference to one long-lived Block costs no memory.

Ten ops pass flat (`len`, `at`, `block_get`, `=`, `!=`, both `select` branches, plus `cons`, `block_set` and `hwrite` as known-correct controls). The probes that once leaked by design all pass now: a Block written into a heap cell (fixed in v1.50), and `pair` and a nested `cons`, fixed in v1.53 when a Block became the owner of the Blocks inside it and releases them when it is freed.
