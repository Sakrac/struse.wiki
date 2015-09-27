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
7. No indentation required for instructions, meaning that labels can't be mnemonics or directives.

#Examples

Using scoping to avoid local labels

```
    // set zpTextPtr to a memory location with text
    // return: y is the offset to the first space.
    //  (y==0 means either first is space or not found.)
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