Directionals are commands that modify the direction of the IP. In the description, we will refer to the directions with the cardinal directions (North, East, South and West). The diagram below shows what direction each command changes it to (`I` is the IP position).

    NW    N    NE
      . . . . .
      . ˋ ˆ ´ .
    W . ‹ I › . E
      . ‚ ˇ ˎ .
      . . . . .
    SW    S    SE

| Command | New direction | Description |
|:-------:|:-------------:|:-----------:|
| `¡` | N/A | Move up a level. |
| `!` | N/A | Move down a level |
| `‹` | West | Turn the IP to the west |
| `›` | East | Turn the IP to the east |
| `ˆ` | North | Turn the IP to the north |
| `ˇ` | South | Turn the IP to the south |
| `´` | North East | Turn the IP to the north east |
| `ˋ` | North West | Turn the IP to the north west |
| `‚` | South West | Turn the IP to the south west |
| `ˎ` | South East | Turn the IP to the south east |
| `/` | N/A | Mirror the IP to bounce off the "wall" |
| `\` | N/A | Mirror the IP to bounce off the "wall" |
| `·` | N/A | Pop `x`, `y` and `z`, move to `(x, y)` on level `z` |
| `?` | N/A | Skip the next command |
| `¿` | N/A | Pop `x` and if `x`, skip the next command |
| `Ψ` | N/A | Pop `x`. If `x`, continue in the current direction, else turn 90° |
| `¨` | N/A | Pop `x`. If `x`, reflect the current direction (N -> S, E -> W etc) |
| `%` | N/A | Jump to the next `%` in the level. If there is none, `%` is a no-op |

## Mirrors

### `/`

| Current IP direction | New IP direction |
|:--------------------:|:----------------:|
| East | North |
| West | South |
| North | East |
| South | West |
| North West | South East |
| North East | North East |
| South West | South West |
| South East | North West |

### `\`

| Current IP direction | New IP direction |
|:--------------------:|:----------------:|
| East | South |
| West | North |
| North | West |
| South | East |
| North West | North West |
| North East | South West |
| South West | North East |
| South East | South East |