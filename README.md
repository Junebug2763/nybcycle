# Nybcycle

Nybcycle is a compact esoteric programming language that uses 4-bit nybbles instead of bytes, achieving approximately 50% size reduction compared to Brainfuck while maintaining Turing completeness.

## Instruction Set

Each byte in a Nybcycle program contains two instructions (high nybble and low nybble), allowing two operations per byte.

| Nybble | Opcode | Instruction | Description |
|--------|--------|-------------|-------------|
| 0x0    | DEC    | Decrement   | Decrement current memory cell (wraps around: 0 → F) |
| 0x1    | INC    | Increment   | Increment current memory cell (wraps around: F → 0) |
| 0x2    | LEFT   | Move Left   | Move memory pointer one cell to the left |
| 0x3    | RIGHT  | Move Right  | Move memory pointer one cell to the right |
| 0x4    | LOOP_START | Loop Start | Begin loop; skip to matching LOOP_END if current cell is 0 |
| 0x5    | LOOP_END   | Loop End   | End loop; jump back to matching LOOP_START if current cell is non-zero |
| 0x6    | OUTPUT | Output     | Output current cell and next cell as hexadecimal digits |
| 0x7    | INPUT  | Input      | Read two hexadecimal digits into current cell and next cell |

## Memory Model

- **Linear memory tape**: 30,000 cells
- **Cell size**: 4 bits (0x0 - 0xF)
- **Pointer**: Initially at cell 0
- **Initialization**: All cells start at 0x0
- **Boundaries**: Pointer wraps or stops at memory boundaries (implementation-dependent)

## Program Format

Nybcycle programs are binary files containing raw bytes. Each byte encodes two instructions:
- High nybble (bits 7-4): First instruction
- Low nybble (bits 3-0): Second instruction

### Example: Byte 0x31

```
0x31 = 0011 0001 (binary)
High nybble: 0x3 (RIGHT)
Low nybble:  0x1 (INC)
```

This byte executes: Move right, then increment the current cell.

## Getting Started

### Compilation

```bash
gcc -o nybcycle nybcycle.c -Wall -Wextra
```

### Running Programs

```bash
./nybcycle program.nyb
```

## Example Programs

### Hello World (HW)
Output "48" (hex) which represents "H" (0x48 in ASCII, though Nybcycle outputs nybbles)

```
Program bytes: 11 11 11 11 11 11 11 11 13 13 13 13 11 11 11 11
(Build up to 8, then add 4 more using different operations)
```

### Infinite Loop

```
Program: 44 45
Byte 0x44: LOOP_START, LOOP_START (nested)
Byte 0x45: LOOP_END, LOOP_END
```

### Simple Increment and Output

```
Program: 11 16
Byte 0x11: INC, INC (cell now = 0x2)
Byte 0x16: OUTPUT, no-op (outputs "2")
```

## Implementation Notes

### Loop Matching
- Loops support arbitrary nesting depth (up to 1000 levels)
- When encountering LOOP_START with cell = 0, the interpreter jumps to the matching LOOP_END
- When encountering LOOP_END with cell ≠ 0, the interpreter jumps back to matching LOOP_START

### Input/Output
- **OUTPUT**: Outputs the hex digit of current cell, then hex digit of next cell
- **INPUT**: Reads hexadecimal characters from stdin (0-9, A-F, a-f) into current and next cells

### Undefined Behavior
- Moving pointer beyond memory boundaries (implementation may wrap or clamp)
- Accessing uninitialized memory (defaults to 0x0)

## Comparison with Brainfuck

| Aspect | Brainfuck | Nybcycle |
|--------|-----------|----------|
| Unit | 1 byte per instruction | 2 instructions per byte |
| Code Size | 100% | ~50% |
| Memory Cell Size | 8 bits | 4 bits |
| Operations | 8 | 8 |
| Turing Complete | Yes | Yes |

## Writing Programs

To create a Nybcycle program:

1. Plan your algorithm
2. Convert to instructions (0x0-0x7)
3. Pair instructions into bytes (high nybble first)
4. Write as binary to a `.nyb` file

Example in Python:
```python
instructions = [0x1, 0x1, 0x1, 0x6]  # INC, INC, INC, OUTPUT
program = bytes([(instructions[i] << 4) | instructions[i+1] 
                  for i in range(0, len(instructions), 2)])
with open('program.nyb', 'wb') as f:
    f.write(program)
```

## Limitations

- No standard library or built-in functions
- Limited debugging capabilities
- No string literals (must compute character values)
- Nybble overflow/underflow wraps (0x0 - 1 = 0xF)

## License

Nybcycle is released under the MIT License.

## Author

Created by Junebug2763

## Contributing

Contributions, optimizations, and example programs are welcome!