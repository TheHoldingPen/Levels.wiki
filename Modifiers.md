Modifiers are characters that directly precede an atom that change the effect of said atom. Modifiers preceding commands that aren't atoms, for example `»` is a no-op. We refer to the succeeding atom as a modifiers "key".    "(array)" means that it only works on array type memory (stack, tape, set etc)

| Command | Name | Description |
|:-------:|:----:|:-----------:|
| `"` | Map | Map the key over the entire memory system |
| `#` | Co-ords | Take `x`,`y` as lists, apply the key to atoms at the co-ordinates in `x` and `y` |
| `$` | Sort | Sort the memory by the key (array) |
| `'` | Flatten | Flatten the result for the key |
| `(` | Filter keep | Keep all values that return a truthy value when run through the key |
| `)` | Filter discard | Discard all values that return a truthy value when run through the key |
| `,` | Repeat | Take `x`, repeat key `x` times |
| `:` | Contains | Take `x`, only keep `key(x)` if it contains `x` |
| `;` | While | Take `x`, while `x`, run key |
| `^` | If | Take `x`, if `x`, run key |
| `_` | Indicies | Take `x`, apply key to values at indicies in `x` (array) |
| <code>`</code> | Reduce | Take `x`, reduce `x` by key |
