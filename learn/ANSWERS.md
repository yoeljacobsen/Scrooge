# Answers (read after running each program)

**01_postfix**: `6`, `14`, `2`. The operand pushed first is the left one (`10 4 -` is 10 - 4); there is no precedence, so `2 3 4 * +` is 2 + 12 and `20 2 5 * /` is 20 / 10. Spec section 1, Postfix.

**02_frames**: `8`, `7`. `-> [ width ]` names the top value; every mention of a name pushes it again, so `width low width 2 / +` leaves 8 and 3 + 4. Spec section 2.

**03_loops**: `10`, `64`. The loop's carried value is named after the index (`[times| i total |`) and the body leaves the next value: 0+1+2+3+4. `until [ c ]` is tested before each trip: 1, 2, 4, ..., 64 is the first over 50. Spec section 3.

**04_cond**: `small`, `medium`, `large`, `2`. A cond ladder is `else [ next cond [ ... ] else [ ... ] ]`; `vt vf flag select` gives vf when the flag is 0. Spec section 3.

**05_numbers**: `-3`, `3`, `2.25`, `-3`. Int `/` rounds down (-9 / 4 is -2.25, down to -3) and `mod` is the matching remainder (-9 - (-3 x 4) = 3); a Float division needs two Floats; `floor` rounds down. Spec sections 1 and 7.

**06_blocks**: `[ 3 1 2 ]`, `[ 0 2 6 ]`, `15`. `cons` puts the value at the front; the map body gets the index and the value (`v i *`); a fold's start goes before the Block. Spec sections 3 and 7.

**07_records**: `2`, `2`. `counter 1 Counter_hits_add` adds in place; a setter takes the record first and the value last, so `c c Counter_hits c Counter_misses * Counter_misses_set` pushes the record, then computes the value (2 x 1). Spec section 5.

**08_and**: `**0` then `*0`. `and` takes two values, so `1 loud` runs even though the left side is 0; `and_then [ ]` skips its body when the left side is 0. Spec section 3.

**09_fix_order**: the value came first: `5 cells 2 hwrite`. Every word that stores into something takes the container first and the value last: `cells 2 5 hwrite`. The message says the same kinds of values are there in another order. Spec section 5, Heap cells (the argument order of every word that stores).

**10_fix_count**: the body leaves `width` as well as the area, one value more than the signature gives; the message lists both values and their lines. Delete the last `width`: `width height *`. Spec section 2.
