# MicroKime (name is WIP)

## General Specifiactions

- 640 x 480 resolution
- 4MB RAM
- 2MB VRAM
- 2 Video Modes
- Xbox360-Like Controller
- 16 32bit registers
## Memory Map

**RAM:**

0000 0000h - 003F FFFFh

**VRAM:**

0040 0000h - 005F FFFFh


**Sprite RAM**

0060 0000h - 0060 0FFFh

**I/O Registers**

0060 1000h - 0060 1FFFh

## CPU Instructions

Opcode format:

|24 free bits, varies on every instruction|| 8bit instruction|

CONTROL FLOW INSTRUCTIONS:

jmp imm

| 24bit immediate value||0000 0001|

Note: the immediate value will be interpreted as signed (this does pc += imm)

jmp to reg

| 20 bit immediate value||4 bit reg||0000 0010|

Note: the register and the immediate values will be interpreted as signed (this does pc += reg + imm)

call imm | Pushes PC to the stack and then jumps to the immediate address

|24 bit immediate value||0001 1011|

call reg | Pushes PC to the stack and then jumps to the address calculated by the sum off immediate and register

|20 bit immediate value||4 bit reg||0001 1100|

ret | Pops the the stack, and then jumps to the poped value

|24 bit unused*||0001 1101|

cond | Compares reg1 and reg2 by the condition** stored in the cond** immediate value, if the condition is true, skip the next opcode(pc += 4), if not 
execute as normal

|16 bit unused*||4 bit reg1||4 bit reg2||4 cond** immediate||0001 1110|

MATH INSTRUCTIONS:

add reg2 to reg1

| 16 bit immediate value||4 bit reg2||4 bit reg1||0000 0101|

sub reg2 to reg1

| 16 bit immediate value||4 bit reg2||4 bit reg1||0000 0110|

and reg2 to reg1

| 16 bit immediate value||4 bit reg2||4 bit reg1||0000 0111|

or reg2 to reg1 (reg2 |= reg1)

| 16 bit immediate value||4 bit reg2||4 bit reg1||0000 1000|

xor reg2 to reg1

| 16 bit immediate value||4 bit reg2||4 bit reg1||0000 1001|

add imm to reg 

| 20 bit immediate value||4 bit reg||0000 1100|

sub imm to reg 

| 20 bit immediate value||4 bit reg||0000 1101|

and imm to reg 

| 20 bit immediate value||4 bit reg||0000 1110|

or imm to reg 

| 20 bit immediate value||4 bit reg||0000 1111|

xor imm to reg 

| 20 bit immediate value||4 bit reg||0001 0000|

lsh imm to reg

| 20 bit immediate value||4 bit reg||0001 0001|

rsh imm to reg

| 20 bit immediate value||4 bit reg||0001 0010|

rl imm to reg

| 20 bit immediate value||4 bit reg||0001 0011|

rr imm to reg

| 20 bit immediate value||4 bit reg||0001 0100|

lsh reg2 to reg1

| 16 bit immediate value||4 bit reg2||4 bit reg1||0001 0101|

rsh reg2 to reg1

| 16 bit immediate value||4 bit reg2||4 bit reg1||0001 0110|

rl reg2 to reg1

| 16 bit immediate value||4 bit reg2||4 bit reg1||0001 0111|

rr reg2 to reg1

| 16 bit immediate value||4 bit reg2||4 bit reg1||0001 1000|

MEMORY INSTRUCTIONS:

mov imm to reg

| 20 bit immediate value||4 bit reg||0000 0011|

mov reg2 to reg1

| 16 bit immediate value||4 bit reg2||4 bit reg1||0000 0100|

wrt reg1 reg2 (ram[reg1] = reg2)

| 16 bit empty (can be anything)||4 bit reg2||4 bit reg1||0000 1010|

wrt imm (ram[reg] = imm)

|20 bit immediate value||4 bit reg address||0000 1011|

STACK INSTRUCTIONS:

psh | Pushes the registers in the stack

|8 bits unused*|| 16 bit bitmap representing each register(bit 0 represents if reg0 is pushed)||0001 1001|

pop | Pops the registers off the stack

|8 bits unused*|| 16 bit bitmap representing each register(bit 0 represents if reg0 is poped)||0001 1010|

*reading unused bits may yield random values

**condition
```
0 - Equals
1 - Not Equals
2 - Lesser than
3 - Greater than
4 - Lesser or Equal than
5 - Greater or Equal than
6 - Is Zero
7 - Isn't Zero
8 - Always False
9-15 - Always True
```

## Video

Bitmap Mode:

- RGBA format

The following bits represents a valid bitmap pixel:
```
11111111 00000000 11111111 11111111
   RED    GREEN     BLUE    ALPHA
```
The pixels are read from vram 40 0000h - 52 C000h
