# What does program structure look like in Levels?

Let's use our imagination here to understand how Levels works. Imagine a single square made of dots (like below) floating in 3D space, with nothing around it. Now, imagine that square has many square identical to it below it. That is the command structure of Levels. Each "level" is a separate program in itself that interacts with the programs above and below it. One level would look like this

    . . . .
    . . . .
    . . . .
    . . . .

But scaled up between 1 command (`.`) and however many commands you need. Each level is a 2D program on an *square* board, which falls to a lower level when the Instruction Pointer (IP) reaches the edge. If the IP is on the lowest level, it wraps around to the top level.

# What consists of a "program" in Levels?

A program in Levels is a group of files, each containing a "level" of the program (see above). These can interact with each other using certain structure commands to navigate between each level.

The way that you execute the whole program from the command line is to use the following syntax

    $ python levels.py "file.lv" "file.lv" "file.lv" | 10 10 10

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
| `-t` | `--self-modifying` | Adds self-modifying memory to the memory systems |
| `-a` | `--accumulator` | Adds accumulator memory to the memory systems |
| `-c` | `--string` | Adds string memory to the memory systems |
| `-g` | `--code-golf` | Removes trailing commands from each file, then outputs the total length in bytes of the program | 

Each flag can also follow a file input, making the flag only apply to that file. For example,

    $ python levels.py "file1.lv" "file2.lv" -d "file3.lv" 

would only apply `--debug` whenever `file2.lv` was being run. If you want to make flags global, use the following syntax

    $ python levels.py "file.lv" "file.lv" | 10 10 10 | -flags

Due to the flexible command line usage, `|` is used to separate the 3 program inputs, files, data and flags. If a memory type flag is used directly after a file e.g.

    $ python levels.py "file.lv" -a "file.lv"

then the memory system of that file is automatically set to the given system.

# Input and Output

The overall program uses various different memory systems, but each one uses a global input and a global output stack, which can be modified by each level, dependant of each other i.e. the changes that 1 level does affects the entire program. Input can be given at the start of the program from the command line and from Python's interactive input `sys.stdin` during runtime. Output is piped directly to STDOUT when commanded to, which is displayed on the window during runtime.

The `--file-io` or `-f` flag changes this by retrieving input from a text file called `stdin.txt` and will pipe output to `stdout.txt`.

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
- Self-modifying
- Accumulator
- String

## Default Memory

### Stack

The stack is a vertical array, where commands operate on the topmost elements by popping (removing) and pushing (adding). The stack can contain strings, floats, integers, complex numbers and lists, and can be fairly easy to manipulate.

### Tape

The tape is a horizontal list of integers which can be operated on. Commands operate on 1 value on the tape, which can be moved with moment commands. One famous example of a programming language with a tape is [brainfuck](https://en.wikipedia.org/wiki/Brainfuck). The tape, at the start of the program, would look something like

    ... 0 0 0 0 0 0 0 ...

extending into infinity (or as much as possible) on either side.

### Playing Field

This is a memory system that I'm playing around with at the moment, so bear with me. The memory system is akin to that of the command board of a 2 dimensional language, where commands store values in the field. Essentially it is a 2 dimensional tape, with a structure similar to

    0 0 0 0 0 0 0
    0 0 0 0 0 0 0
    0 0 0 0 0 0 0
    0 0 0 0 0 0 0

(this being a tiny chunk, obviously). Commands would store and retrieve values from the field, and other commands would move the Memory Pointer (MP) around the field.

### Accumulator Queue

This is a system similar to a stack, but rather than the values joining the queue at the top, they join at the bottom, and leave from the top (like an actual queue). Commands would either operate on the top of the bottom values of the queue, and when a value is *dequeued* (leaves the queue), the indexes of each value would decrease (they get closer to the front of the queue)

## Additional Memory

### Set / Sorted Stacks

Set stacks are stacks in which all elements are unique. However, in order to retain computational abilities, the elements remain in the order they were placed, rather than being unordered as sets are.

Sorted stacks are stacks where the stack is sorted. In order to access specific elements in the stack, either commands are given indexes are arguments to retrieve the values from, or the command pops values until it reaches the value it wants. If this system is used, 2 stacks are usually used, in order to preserve values.

### Self modifying

This is a memory system in which the data is stored as the program. For instance, if the code for the level was

    abc
    def

then the memory system would look like

    ... -1  -1  -1  -1  -1 ...
    ... -1  97  98  99  -1 ...
    ... -1 100 101 102  -1 ...
    ... -1  -1  -1  -1  -1 ...

Commands that take more than 1 argument pop from the input stack automatically, until they have enough arguments.

### Accumulator / String

The accumulator is simply a numerical value that contains an integer between -inf and +inf. It is never converted to a character, but commands can output it as a Unicode value.

The string is similar to a stack, but rather than values being pushed to it, they are added to the end of the string. As there is no inherent delimiter, it is up to the user to retrieve the correct characters.

## Value transport

As the memory systems are indepedant of one another, the only way to transport one value to another level is by value transport. Essentially, as the IP operates over commands, its internal value changes to match the result of each command. When the IP changes levels, *this value stays constant*, meaning that it is possible to transfer data from one level to another.