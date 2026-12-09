# Learning Scrooge: check yourself before you write code

Ten small programs. For 01 to 08, **write down what you expect it to print, then build and run it**:

```bash
compiler/scroogec_fast -L library -o /tmp/learn learn/01_postfix.sg && /tmp/learn
```

For 09 and 10, check the program (`compiler/scroogec_fast -L library --check-only learn/09_fix_order.sg`), read the message and fix the program until it prints what its comment says.

A prediction that was wrong is the useful result: it shows a rule you have not yet got. Find the rule (the section of `spec/scrooge_spec.md` named in `ANSWERS.md`), read it again, and note it in your own notes before you go on. Read `ANSWERS.md` only after you have run each program.
