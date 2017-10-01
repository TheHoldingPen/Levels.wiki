Atoms are commands with different meanings, depending on the memory system used. Globals are atoms that have the same effect, no matter what level they are used on. Directionals and modifiers also count as "globals" but are a more specific branch. These commands also allow for the transport of data between levels, through the global stack. 

¥£¢

| Command | Effect |
|:-------:|:------:|
| `@` | Terminate program |
| `ð` | Gather `ð`ata from each level as a tuple and set the IP value to that tuple |
| `ª` | Collect `ª`ll input into the input stack |
| `º` | Push the IP value to the `º`utput stack |
| `₽` | Pop `x` from the output stack, `₽`rint `x` |
| `§` | Retrieve IP value `x`, string evaluate `x` then, working down levels, goto the first appearance of `x` |
| `€` | Retrieve IP value `x`, set IP value to tuple of results from `€`ach level, run with argument `x` |
| `•` | Take the next command, and apply said function to the IP value whenever a command is run (example below) | `₩` | `₩`ait for the number of seconds equal to the IP value |

Être fini.

### An example for `•`

    • + 1 ˇ
    ˇ 3 2 ‹
    › 4 5 ˇ
    . . @ ‹

compiles into the flattened code of `•+12345@` which computes the 5th triangular number. The implementation in python would look something like

    def dot_reduce(command, program):
        ip_value = 0
        for char in program:
            ip_value = command(ip_value, execute(char))
        return ip_value

Essentially, it is a reduce function that applies to the IP value, and the result of each command.