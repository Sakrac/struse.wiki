#Asm6502 Documentation

Asm6502 is a struse example that implements a simple 6502 macro assembler.

Every assembler seems to add or change its own quirks to the 6502 syntax. This implementation aims to support all of them at once as long as there is no contradiction.

To keep up with this trend Asm6502 is adding the following features to the mix:

1. Full expression evaluation everywhere with operations like +, -, \*, /, <<, >>, &, | and ^ in addition to parenthesis. (\* conflicts with 'current address' but the evaluator tries to resolve what the intention was).
2. C style scoping within '{' and '}' and '!' to indicate start pc of scope and '%' end pc of scope. This means you can write lda #0; ldx #8; {; sta Label,x; dex; bpl !; }; (where ; represents line breaks) to construct a loop without adding a label.
3. Reassignment of labels. This means there is no error if you declare the same label twice, but on the other hand you can do things like label = label + 2.
4. Local variables can be defined in a number of ways, such as leading period (.label) or leading at-sign (@label) or terminating dollar sign (label$).
5. Directives support both with and without leading period.
6. Labels don't need to end with colon, but they can.
7. No indentation required for instructions, meaning that labels can't be mnemonics, macros or directives.
8. As far as achievable, support the syntax of other 6502 assemblers.

In summary, if you are familiar with any 6502 assembler syntax you should feel at home with Asm6502. If you're familiar with C programming expressions you should be familiar with '{', '}' scoping and complex expressions.

### References

* [6502 opcodes](http://www.6502.org/tutorials/6502opcodes.html)
* [6502 opcode grid](http://www.llx.com/~nparker/a2/opcodes.html)

## Features

* **Code**
* **Comments**
* **Labels**
* **Directives**
* **Macros**
* **Expressions**

### Code

Code is any valid opcode and addressing mode. At the moment only one opcode per line is assembled.

### Comments

Comments are currently line based and both ';' and '//' are accepted as delimiters.

### Expressions

Anywhere a number can be entered it can also be interpreted as a full expression, for example:

```
Get123:
    bytes Get1-*, Get2-*, Get3-*
Get1:
	lda #1
	rts
Get2:
	lda #2
	rts
Get3:
	lda #3
	rts
```

Would yield 3 bytes where the address of a label can be calculated by taking the address of the byte plus the value of the byte.

### Labels

Labels come in two flavors: **Addresses** (PC based) or **Values** (Evaluated from an expression).  An address label is simply placed somewhere in code and a value label is follwed by '**=**' and an expression. All labels are rewritable so it is fine to do things like NumInstance = NumInstance+1. Value assignments can be prefixed with '.const' or '.label' but is not required to be prefixed by anything.

*Local labels* exist inbetween *global labels* and gets discarded whenever a new global label is added. The syntax for local labels are one of: prefix with period, at-sign, exclamation mark or suffix with $, as in: **.local** or **!local** or **@local** or **local$**. Both value labels and address labels can be local labels.

### Directives

Directives are assembler commands that control the code generation but that does not generate code by itself. Some assemblers prefix directives with a period (.org instead of org) so a leading period is accepted but not required for directives.

* **ORG** (same as **PC**): Set the current compiling address.
* **LOAD** Set the load address for binary formats that support it.
* **ALIGN** Align the address to a multiple by filling with 0s
* **MACRO** Declare a macro
* **EVAL** Log an expression during assembly.
* **BYTES** Insert comma separated bytes at this address (same as **BYTE**)
* **WORDS** Insert comma separated 16 bit values at this address (same as **WORD**)
* **TEXT** Insert text at this address
* **INCLUDE** Include another source file and assemble at this address
* **INCBIN** Include a binary file at this address

**ORG**

org = $2000
(or pc = $2000)

Sets the current assembler address to this address

**LOAD**

load = $2000

For c64 .prg files this prefixes the binary file with this address.

**ALIGN**

Align $100

Add bytes of 0 up to the next address divisible by the alignment

**MACRO**

See the 'Macro' section below

**EVAL**

Example:
```
    eval Current PC: *
```
Might yield 'Eval (15): "Current PC" : "*" = $2010'

When eval is encountered on a line print out "EVAL (\<line#\>) \<message\>: \<expression\> = \<evaluated expression\>" to stdout. This can be useful to see the size of things or debugging expressions.

**BYTES**

Adds the comma separated values on the current line to the assembled output, for example

```
RandomBytes:
	bytes NumRandomBytes
	{
	    bytes 13,1,7,19,32
		NumRandomBytes = RandomBytes - !
	}
```

byte is also recognized

**WORDS**

Adds comma separated 16 bit values similar to how **BYTES** work

**TEXT**

Copies the string in quotes on the same line. The plan is to do a petscii conversion step.

Example:

```
    text "THIS MIGHT WORK"
```

**INCLUDE**

Include another source file. This should also work with .sym files to import labels from another build. The plan is for Asm6502 to export .sym files as well.

Example:

```
    include "wizfx.s"
```


**INCBIN**

Include binary data from a file, this inserts the binary data at the current address.

Example:

```
    incbin "wizfx.gfx"
```

## Expression syntax

Expressions contain values, such as labels or raw numbers and operators including +, -, \*, /, & (and), | (or), ^ (eor), << (shift left), >> (shift right) similar to how expressions work in C. Parenthesis are supported for managing order of operations where C style precedence needs to be overrided. In addition there are some special characters supported:

* \*: Current address (PC). This conflicts with the use of \* as multiply so multiply will be interpreted only after a value or right parenthesis
* <: If less than is the first character in an expression this evaluates to the low byte (and $ff)
* >: If greater than is the first character in an expression this evaluates to the high byte (>>8)


## Macros

A macro can be defined by the using the directive macro and includes the line within the following scope:

Example:
```
    macro ShiftLeftA(Source) {
        rol Source
        rol A
    }
```

The macro will be instantiated anytime the macro name is encountered:
```
	lda #0
	ShiftLeftA($a0)
```

The parameter field is optional for both the macro declaration and instantiation, if there is a parameter in the declaration but not in the instantiation the parameter will be removed from the macro. If there are no parameters in the declaration the parenthesis can be omitted and will be slightly more efficient to assemble, as in:

```
    .macro GetBit {
        asl
        bne %
        jsr GetByte
    }
```
    

##Examples

Using scoping to avoid local labels

```
    ; set zpTextPtr to a memory location with text
    ; return: y is the offset to the first space.
    ;  (y==0 means either first is space or not found.)
    FindFirstSpace
      ldy #0
      {
        lda (zpTextPtr),y
        cmp #$20
        beq %             ; found, exit
        iny
        bne !             ; not found, keep searching
      }
      rts
```

### Development Status

Currently the assembler is in the first public revision and while features are tested individually it is fairly certain that untested combinations of features will indicate flaws and certain features are not in a complete state (such as the TEXT directive not bothering to convert ascii to petscii for example).

Revisions:
* 2015-09-28 First commit