# tiny: design

A worked example of a language implementation in Scrooge, written to the patterns of the skill guide (sections 0b, 2d, 2e) and kept true to the code. When this file and the code disagree, the code is right: fix this file.

## What it does

`tiny FILE` runs a program in a small language of integers:

```
# the primes below 50
n = 2;
while n < 50 {
  divisor = 2;
  prime = 1;
  while divisor * divisor <= n {
    if n % divisor == 0 { prime = 0; }
    divisor = divisor + 1;
  }
  if prime { print n; }
  n = n + 1;
}
```

Statements: `name = expr;`, `print expr;`, `if expr { ... } else { ... }` (and `else if`), `while expr { ... }`, and a block `{ ... }`. Expressions: integers, variables, `+ - * / %`, comparisons `== != < <= > >=` (1 or 0), unary `-`, parentheses. A test is true when it is not 0. `#` starts a comment to the end of the line.

An error stops the program with one line on standard error, `tiny: FILE:LINE:COL: message`, and status 1, after the output printed before it. The errors: a character that starts no token, a syntax error (`` `;` was expected, found the end of the text ``), a variable read before it is assigned, a division or remainder by zero, and more than 1,000,000 statements (a loop that never ends).

## Layers, one module each, bottom up

| module | what it does | library words it uses |
|---|---|---|
| `fault.sg` | the first error of a run and its line and column; every stage reports through it | `strbuf_new`, `strbuf_add`, `strbuf_add_int` |
| `lex.sg` | the text as a Vec of `Token` records, ending in one `Tok_eof` | `vec_new`, `vec_push`, `block_slice`, `is_digit`, `is_space`, `concat` |
| `ast.sg` | the tree: one `Node` record for every `Kind`, the operators (`Op`), and the tree as text for tests | `vec`, `strbuf_*`, `cons` |
| `parse.sg` | recursive descent over the tokens, one word per rule; the three binary levels share one word through word parameters | `vec_get`, `concat`, `int_to_str` |
| `eval.sg` | the `Machine` (variables, output, fault, step count), `eval` and `exec`, and `run_source`, the whole pipeline | `dict_find`, `dict_set`, `strbuf_*` |
| `tiny.sg` | the command line: read the file, run it in a region, print the output and the error | `arg_or`, `f_read_file`, `fwrite`, `exit` |

Each module has `#test_` words that start from source text (`parse_text`, `run_text`): `--test --deep tiny.sg` runs them all.

## The shapes to copy

- **A tree with kinds.** `Kind` is an `#enum`; one `#record Node` holds every kind, and each field means one thing for every kind that uses it (the list is at the top of `ast.sg`). No field is read by a kind that does not set it, and an `if` with no `else` gets an empty block, so the evaluator never tests for a missing node.
- **Dispatch on an enum.** `eval`, `exec_kind`, `parse_statement` and `parse_atom` are one cond ladder on the kind each, one word per case. No code compares a kind or an operator with a number.
- **Errors with a position.** Every rule returns `( node ok )` or `( value ok )`; the first error sets the `Fault` at its token or node and each caller returns at once (`ok 0 = cond [ node 0 ] else [ ... ]`, or `node ok and_then [ ... ]`). The fault keeps the first error only.
- **Loops that stop early.** A counted loop with `until [ ]`: `1 items vec_len [times| i ok | until [ ok 0 = ] ... ]`. A `while` is a loop over `Flow` (`again`, `finished`, `failed`), bounded by the step limit.
- **A region per unit of work.** `run_file_text` runs the whole program inside `region [ ]`: tokens, nodes, the Dict and the output buffer are freed at its end, and only the two Blocks (output, error) leave it.
- **Tests from source text.** `parse_text` gives the tree as text (`{(print (+ 1 (* 2 3)))}`), `run_text` the output and the error, so a test reads like the language.

## State

- `Lexer` (`#record`): the text, the cursor (pos, line, col) and the token Vec.
- `Parser` (`#record`): the token Vec, the cursor (never past `Tok_eof`) and the fault.
- `Machine` (`#record`): the variables (a Dict from the name, a string, to its Int), the output (a StrBuf), the fault and the step count.

## Signatures (the promises the checker holds)

```
lex            ( text:Block fault:Fault -- tokens:Vec ok:Bool )
parse_program  ( tokens:Vec fault:Fault -- program:Node ok:Bool )
exec           ( machine:Machine node:Node -- ok:Bool )
eval           ( machine:Machine node:Node -- value:Int ok:Bool )
run_source     ( source:Block fault:Fault -- output:Block ok:Bool )
fault_text     ( fault:Fault -- text:Block )                 LINE:COL: message
node_text      ( node:Node -- text:Block )                   the tree, for tests
```

## How to change it

Start with `--map tiny.sg` (the modules and what each declares) and `--callers WORD tiny.sg`; write the test first, from source text; run `--test --deep tiny.sg` after each step.

- **A new operator** (say `&&`): the symbol in `lex.sg` (`is_one_char_symbol`, or `is_two_char_symbol` for two characters); a member of `Op` and its symbol in both tables of `ast.sg` (`arithmetic_op_of` or `comparison_op_of`, and `arithmetic_symbol` or `comparison_symbol`; `test_operator_symbols` checks that they agree); its level in `ast.sg` (`is_product_op`, `is_sum_op`, `is_comparison_op`, or a new level and a `parse_level` line in `parse.sg`); its meaning in `eval.sg` (`arithmetic` or `compare`, or its own case in `apply_op` when it can fail).
- **A new statement** (say `assert expr;`): a keyword in `Tok` and `keyword_kind`; a member of `Kind` and the fields it uses (say so in the list at the top of `ast.sg`), and its text in `write_statement`; a `parse_` word and its line in `parse_statement`; an `exec_` word and its line in `exec_kind`.
- **A new error**: call `fail_at` (eval) or `fail` / `fail_expected` (parse) with the message; the position comes from the node or token.
