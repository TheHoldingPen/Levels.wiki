# What does program structure look like in Levels?

Let's use our imagination here to understand how Levels works. Imagine a single octagon made of dots (like below) floating in 3D space, with nothing around it. Now, imagine that octagon has many octagons identical to it below it. That is the command structure of Levels. Each "level" is a separate program in itself that interacts with the programs above and below it. One level would look like this

      ....
     ......
    ........
    ........
     ......
      ....

But scaled up between 1 command (`.`) and however many commands you need. Each level is a 2D program on an octagonal board, which falls to a lower level when the Instruction Pointer (IP) reaches the edge. If the IP is on the lowest level, it wraps around that level like this. Each edge has a number (1-4) whose matching number shows where the IP reappears.

           1
         .....
     4  ....... 2
       .........
     3 ......... 3
        ....... 
      2  ..... 4
           1

# What consists of a "program" in Levels?

A program in Levels is a group of files, each containing a "level" of the program (see above). These can interact with each other using certain structure commands to navigate between each level.

The way that you execute the whole program from the command line is to use the following syntax

    $ python levels.py "file.lv" "file.lv" "file.lv" -s 10 10 10

Which executes a 3-level program with the inputs `[10, 10, 10]`.

Each file in a program can be different sizes, to accommodate each individual task. Therefore, when referring to programs, we use 2 types of nomenclature: n-level or x-y-z program. If we know the size of each level, in terms of side size, and the number of Levels is less than 5, we refer to the program as an x-y-z program. For example, a program consisting of 3 levels with the respective side sizes of 3, 1 and 6, the program would be a 3-1-6 program. However, if we didn't know any of the level sizes, or the number of levels was greater than 4, we call it an n-level program, where n is the number of levels. So if the side sizes were 3, 7 and unknown, it'd be a 3-level program.

# Flags

You can use a variety of flags from the command line to modify the way Levels runs each program. Each flag is a separate command line argument and so if using Levels in [code golf]( or any other similar competition, each flag counts as an extra 3 bytes. The flags are

| Short form | Long form | Action |
|:----------:|:---------:|:------:|
| `-d` | `--debug` | Outputs a log of data from each command |
| `-r` | `--reset` | Resets the memory of a level when the IP leaves that level |
| `-o` | `--output` | Output the memory system of the IP's level at program termination |
| `-p` | `--print` | Output the memory system of a level after the IP leaves it |
| `-l` | `--levels` | Takes 1 file, repeats it the number of times as the first input, then runs as normal|
| `-i` | `--implicit` | Makes input and output implicit |
| `-e` | `--explicit` | Makes input and output explicit |
| `-f` | `--file-io` | Makes input and output come from and go to certain files in the current directory |
| `-m` | `--memory` | Displays the memory system of each level |
| `-q` | `--set` | Adds set memory to the memory systems |
| `-s` | `--sorted` | Adds sorted stack memory to the memory systems |
| `-t` | `--tacit` | Adds tacit memory to the memory systems |
| `-a` | `--accumulator` | Adds accumulator memory to the memory systems |
| `-c` | `--string` | Adds string memory to the memory systems |

Each flag can also follow a file input, making the flag only apply to that file. For example,

    $ python levels.py "file1.lv" "file2.lv" -d "file3.lv" 

would only apply `--debug` whenever `file2.lv` was being run. If you want to make flags global, use the following syntax

    $ python levels.py "file.lv" "file.lv" -s 10 10 10 -s -r -o

Due to the flexible command line usage, `-s` is used to separate the 3 program inputs, files, data and flags.

# Input and Output

The overall program uses various different memory systems, but each one uses a global input and a global output stack, which can be modified by each level, dependant of each other i.e. the changes that 1 level does affects the entire program. Input can be given at the start of the program from the command line and from Python's interactive input `sys.stdin` during runtime. Output is piped directly to STDOUT when commanded to, which is displayed on the window during runtime.

The `--file-io` or `-f` flag changes this by retrieving input from a text file called `stdin.¯\_(ツ)_/¯` and will pipe output to `stdout.¯\_(ツ)_/¯` because why not?

# Memory

The language has by default 4 different memory systems, but supports up to 9. Each level uses a different memory system, in tandem with the input and output stacks. Each command in the code page has a different meaning, depending on what memory system it uses. The memory systems are completely independent of each other. This means that (aside from value transport), values cannot move from one level to another. The four default memory systems are

- Stack
- Tape
- Playing Field
- Accumulator Queue

Each level is given a memory system from these, with the upper layout getting the stack, the second getting the tape etc.

The additional 5 that can be implemented are

- Set
- Sorted Stack
- Tacit
- Accumulator
- String

## Stack

The stack is a vertical array, where commands operate on the topmost elements by popping (removing) and pushing (adding). The stack can contain strings, floats, integers, complex numbers and lists, and can be fairly easy to manipulate.

## Tape

The tape is a horizontal list of integers which can be operated on. Commands operate on 1 value on the tape, which can be moved with moment commands. One famous example of a programming language with a tape is [brainfuck](. If you have questions about tape memory, google it, because I can't explain it.

_This will be finished in a bit, unable to do it at the moment_