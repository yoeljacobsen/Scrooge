# Scrooge on one screen (v2.36)

Postfix: every word takes its inputs from the stack and leaves its outputs there, so `3 4 + 2 *` is 14. The rules: `spec/scrooge_spec.md` (Part I, each rule with an example and its error; Part II, the library and every detail); the skill guide (`spec/scrooge_skill.md`) is the method.

**Words.** `#name ( inputs -- outputs ) body end`, every parameter tagged: Int, Float, Scalar (either kind of number), Block (an immutable array; a string is a Block of character codes), Ptr (heap cells), File, Unknown, or a type the program declares. Inputs are names in the body, taken off the stack when the word starts (the stack is empty of them until a name is written): `#avg ( total:Int count:Int -- mean:Float ) total to_float count to_float / end`. **Name every word for what it does and every parameter for what it holds** (`put_cell ( cells row value )`, not `_pc ( t r v )`), as the primitives and the library do (`vec_set ( vec index value )`): on a stack the names are the only meaning a value carries, and labels, frame names, ArgumentOrder and every error message use them. The checker warns `ShortName` on a one-letter input of a word with three or more. The body must change the stack by outputs minus inputs, and leave the types the outputs declare; both are checked. Top-level code after the words runs the program: `main`.

**Stack and names.** `dup drop swap over rot` exist, but prefer names: `-> [ a b ]` binds the top two values (a is the deeper one) until the end of the block. Every mention of a name pushes it again. A name is never also a word: an alias or input spelled like one of your words is an error (AliasShadowsWord, ParamNamedLikeWord). `x :name` labels a value with the parameter it is for, checked at the call: `p :ptr 0 :index 5 :value hwrite`; a label does not name the value (to use it again, `-> [ h ]`). A call with 4 or more inputs must have every argument labelled or passed by a matching name, except one whose type no other parameter has (the one Ptr or Float among Ints). A value of the same type as the container it goes into (a Vec pushed into a Vec) is labelled at any length: `vs v :value vec_push`. **One line, one step:** in a word body, end every line that leaves values for a later line by binding them, so that each line starts from an empty stack and every value has a name: `big small - -> [ diff ]`, and on the next line `diff factor *`.

| Construct | Stack effect | Notes |
|---|---|---|
| `f if [ t ] else [ e ]` | ( f -- ... ) | f is a Bool; the only branch (the flag comes first, then `if`; there is no `when`, `unless` or `cond`; `f not if [ b ]` runs b when f is false); both branches have the same net effect; with no `else`, the true branch is net 0; it ends with its `]` (no `then`, no `end`: `end` closes only a definition); to pick a value, `vt vf f select`, the flag last |
| `a and_then [ b ]`, `a or_else [ b ]` | ( a -- v ) | short-circuit; a and the body's one value are Bools. `a b and` computes both first: `v vec_len 0 > and_then [ v 0 vec_get 7 = ]` |
| `n [times| i | b ]`, `lo hi [for| i | b ]` | ( n -- ), ( lo hi -- ) | body net 0; state is named after the index and the body leaves its next value: `0 10 [times| i sum | sum i + ]` leaves 45, and the start goes below the bounds: `0 lo hi [for| i sum | sum i + ]`; `until [ c ]` / `while [ c ]` first in the body stops it, tested before the first trip (a start that meets c runs none) |
| `n [find| i | c ]`, `blk [find| i v | c ]` | ( n -- i ), ( blk -- i ) | the first i whose c is true, or -1 (over a Block, v is its element i): test with `0 <` (none) or `0 >=` (found), not `0 =` |
| `b block_len`, `b i block_get` | ( b -- n ), ( b i -- v ) | a Block's length and its element i, from 0 (`vec_get` and `vec_len` are for a Vec) |
| `blk [map| i v _ | b ]` | ( blk -- blk' ) | b ( i v -- v' ) |
| `start blk [fold| i acc v _ | b ]` | ( start blk -- acc ) | b ( i acc v -- acc' ); the start goes before the Block, like a carried value (v2.07); `cons` puts the value in front, so `nil blk [fold| i acc v _ | acc v cons ]` is blk reversed |
| `'w` before a word with a `f:Word(..--..)` input | | compile-time word parameter: `v 'by_age vec_sort_by`; word parameters come last among the inputs; a `less` word gives a Bool (`a b sort_cmp 0 <`), not sort_cmp's -1 0 1 |

Other loops are words that call themselves in tail position. **What the card leaves out.** `[ 5 -2 9 3 ]` and `"text"` are data Blocks (numbers, or character codes). Unknown (what `block_get`, `vec_get` and `dict_get` give) fits any parameter, and any value fits an Unknown parameter. A word that stores or prints leaves nothing: `d k v dict_set`, `v x vec_push`, `p x Pt_x_set`, `s str_print`, `n print_int`, `c print_char`; one that makes something leaves it: `b x cons` (the new Block), `s 2 3 block_slice` (start 2, count 3), `d k 0 dict_get_or` (the value or 0). `to_int` takes any number (an Int as is). A short program needs no `region`. The compiler checks every call and says what is wrong: write the program as the card shows it rather than re-checking each word.

**Numbers.** `3` is an Int and `3.0` a Float. `+ - * / min max` and `< > >= <= = !=` take two numbers of one kind: `x 2.0 *` and `x 0.0 >` for a Float x, and an Int with a Float is a TypeError; convert with `to_float`, `to_int` or `floor`. Indexes, counts, loop bounds, `mod` and the bit words are Ints. **Bool** is the type of `true` and `false`, of a comparison and of `and or not`, and `if` `and_then` `or_else` `until` `while` `find` `select` take one; a Bool is not a number and a number is not a Bool: `flag bool_to_int` is 1 or 0 (to count or store it), and `n 0 !=` makes an Int a Bool (`n 0 =` for zero). a shift takes the value, then the count: `1 k bitshl` is 2^k (`k 1 bitshl` is 2k). Int `/` and `mod` round down: `-7 2 /` is -4, `-7 2 mod` is 1; `7.0 2.0 /` is 3.5. `'a'` is the Int 97 (`'\n'` 10, `'\0'` 0); a string has the same escapes, `\n` `\t` `\r` `\0` `\\` `\"`, and no others (`"\d"` is a ParseError; write `"\\d"`). Print a Float with decimals: `x 2 print_float`, or `x 2 float_to_str`.

**Heap.** `n hnew` gives n cells, each the integer 0; `p i hread`; `p i v hwrite`. `region [ body ]` frees everything the body allocated when it ends, and may leave numbers and Blocks (`region [ q run ] -> [ ok ]`); storing it into something older is a RegionEscape error. Every word that stores into something takes it first and the value last: `p i v hwrite`, `b x cons`, `fh ch fputc`, `d k v dict_set`. A range is a start and a count everywhere (`hmove`, `hfill`, `bytes_to_block`, `block_slice`). For numbers or bytes in bulk use a compact array: `n floats_new` (also `ints_`, `bytes_`), `a i floats_get`, `a i x floats_set`. Inner loops: `floats_dot`, `floats_axpy`, `floats_sum`, `floats_argmax` and the rest (in C). `#record Pt x Float 1 0.0 y Float 1 0.0 end` (each field: name, type, count, initial value: a number, `nil` for a Block, `hnull`, an enum member, or a word that makes a Floats, Vec or Dict) gives the type `Pt`, `Pt_new`, `p Pt_x`, `p v Pt_x_set` (record first), and for a number field `p 1.0 Pt_x_add` (adds in place); no field may be named `size`, `new`, `of`, `raw` or `end`; a field word takes the record, so any other change names it twice: `p p Pt_x 2.0 * Pt_x_set`.

**Types of your own.** `#enum Tok num ident op end` gives `Tok_num` .. `Tok_op` (members are always prefixed), `Tok_name`, `Tok_count`, `Tok_of` and `Tok_raw` (so no member may be named `name`, `count`, `of` or `raw`); a Tok compared with a plain number is a TypeError. `#type Row Int end` gives `Row_of` and `Row_raw`. `#struct Pt x Int y Int end` is an immutable value: `1 :x 2 :y Pt_make`, `p Pt_x`, `p 5 Pt_with_x` (a new Pt); `=` and sorting go field by field.

**Library** (`use "name"` at the top of each file that calls it):
- `vec` (`Vec`): `vec_new vec_push vec_get vec_set vec_len vec_pop vec_sort vec_sort_by sort_by`, and `rows terms 'before vec_sort_by_ctx` when the order needs a value (`#before ( terms left right -- f )`).
- `dict` (`Dict`, integer or string keys): `dict_new dict_set dict_get dict_find dict_get_or dict_has dict_del dict_add`.
- `strings` (`str_print int_to_str str_to_int find_sub str_split str_pad_left`, and the builder `n strbuf_new`, `b s strbuf_add`, `b strbuf_to_str`); `file` (`f_read_file f_write_file`); `args`; `util` (`assert expect expect_eq`); `numeric`; `bitread` (bits of a file or Bytes, LSB first: `fh 65536 br_from_file`, `br n br_get`, `br br_align`, `br dst off n br_bytes`). Lines: `fh freadline`, or `fh a freadline_into` into a Bytes.
- `x to_str` gives any value as text; `x trace` prints it to stderr with its line. Which words for which job (a file as a stream, bits, a list, a table, arguments, stopping with a message): skill guide section 0d. A whole program in modules with tests: `examples/wavstat/`; an interpreter (a tree, a parser, errors with positions): `examples/tiny/`.

**Tests.** A file's `#test_name ( -- ok:Bool )` words run with `--test FILE` (the file needs `use "util"`); `expect_eq ( got want label -- ok )` says what differed, and several checks end in one Bool, one `and` after each check but the first, none after the first: `#test_parse ( -- ok:Bool ) "12" parse 12 "two" expect_eq "-3" parse -3 "neg" expect_eq and "0" parse 0 "zero" expect_eq and end`. A test whose code must stop the program begins `"msg" expect_stop` and passes when it stops with msg on stdout or stderr. `--test` stops a test that runs over 60 s and names it (`--test-timeout N` to change). A runtime fault exits with status 70, `abort` and `1 exit` with 1; both print the running words, and an `-O0` build adds the line of each call.

**Tools.**
- `scroogec_fast --init` first, in your project directory (`AGENTS.md`: the rules most often broken, which your coding agent keeps after its context is compacted). `scroogec_fast -L library --lookup NAME... [FILE]` (signatures, several names in one call), `--apropos TERMS`, `--explain ErrorClass`, `--stack WORD FILE` (the stack after each line), `--words FILE...`; `--profile` builds a program that prints the time per word.
- Before calling into another module, read its signatures with `--words MODULE`. Read with `--words FILE` and `--show NAME FILE`; change a word with `--edit FILE` and its new definition on stdin (FILE: the module you are working on), checked and undone if it breaks FILE; one edit may also `delete NAME`, `rename OLD NEW`, `move NAME MODULE`. `--test --deep MAIN` runs every module's tests.
- `--check-only FILE...` checks each file; `-o prog FILE` builds; `--unchecked-calls FILE` lists calls with unlabelled arguments; `--labels-required N` (default 4, 0 for never).

**Mistakes that cost the most.**
1. A name mentioned once too often, or not at all (ArityMismatch: read the per-line depths and the values left with their lines, or run `--stack`). A loop's carried values are named after its index (`[times| i sum |`); a body that takes an unnamed value from below the loop is an error.
2. Arguments in the wrong order. The container (cell, Block, collection, file, record) comes first and the value last, in every word, setters too: `st 5 St_count_set`, not `5 st St_count_set`. Write the container, then compute the value. Look the word up, and label them.
3. A code compared with a number: give codes an `#enum`, and keep them one: no dispatch on ranges of numbers, no generic fields (`a b c`), no stack of your own for values, no mode flags, no superseded or debug code left in. These make a large program unsafe for its next reader to change: skill guide sections 2e and 2f, and `examples/patterns/patterns.sg`; coming from Go, section 0e.
4. Large words. One word, one job, up to 60 tokens; split where a word does two jobs. A decision among cases is one if ladder (`else [ c if [ .. ]`, one level). Each word gets a test; a `#test_` word has no token limit, only the nesting one.
5. Writing a list, a hash map or a sort yourself: use `vec`, `dict` and `sort_by`.
6. Progress that never appears: stdout is block-buffered when redirected to a file. Print progress to `f_stderr`, or follow it with `f_stdout fflush drop`.
7. Memory that only grows: heap cells, compact arrays, records, Vec and Dict are not collected. Allocate working arrays once (record fields) and pass them in, or put `region [ ... ]` around each unit of work (a block, a query, a file); everything it allocated is freed at its end. The compiler warns `AllocInLoop` when a loop allocates. Every word on a line runs: `keep row copy_row v push_if` copies even when keep is false, so put such work inside the branch (`keep if [ v row copy_row vec_push ]`); `--profile` counts each word's allocations.
8. A field word takes its record: `st St_pos` leaves only the field, so `st St_pos n step` with `step ( st pos n )` is one value short. Push the record once for each word that takes it: `st st St_pos n step`; to add to a number field, `st 1 St_pos_add`.
9. Names that say nothing: `_sat ( m i x )` type-checks, then a wrong argument order or a value one short is invisible at the call and the message says `parameter 'x'`. Name words and parameters for what they are.

```scrooge
use "vec"
use "strings"
#enum Shape circle square end
#record Item shape Shape 1 Shape_circle width Int 1 0 end
#make_item ( shape:Shape width:Int -- item:Item ) Item_new -> [ item ] item shape Item_shape_set item width Item_width_set item end
#by_width ( left:Item right:Item -- flag:Bool ) left Item_width right Item_width < end
#show_item ( item:Item -- ) item Item_shape Shape_name str_print 32 print_char item Item_width print_int 10 print_char end
#main ( -- )
  4 vec_new -> [ v ]
  v Shape_square 3 make_item vec_push
  v Shape_circle 1 make_item vec_push
  v Shape_square 2 make_item vec_push
  v 'by_width vec_sort_by
  v vec_len [times| i | v i vec_get show_item ]
end
main
```
prints `circle 1`, `square 2` and `square 3` on three lines.
