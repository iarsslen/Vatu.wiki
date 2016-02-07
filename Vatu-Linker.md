## Vatu Linker Options
* -v or --verbose : Print details during executionion.
* -t or --target  : Target output (flat,tiny (DOS COM) or vexe (Vatu Executable))
* -e or --entry   : Specifies the entry point label name by default (___vatu_entry)
* --origin        : Specifies the origin of the program
* -a or --align   : Binary alignement (4 by default)
* --int           : Install interrupts
* -o or --out     : Output binary file

## Linker Input Format
Vatu linker requires elf object files as input generally 16 bits code compiled by nasm.

## What is referenced by default
Vatu linker will automatically reference the directives (PROGRAM_ORG & PROGRAM_END) and it will automatically mark them in their proper location.

## Limits 
Vatu linker is still experimental for now no bug has appeared, but it still require some good standard implementation & other output format support.
