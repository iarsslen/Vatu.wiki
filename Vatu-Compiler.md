## Vatu Compiler Options
*  -v, --verbose          (Default: False) Print details during execution.
*  -g, --debug            (Default: False) Debug option
*  -f, --float            (Default: False) Floating point support
*  -p, --platform         (Default: Intel16) Platform
*  -t, --target           (Default: flat) Target output [flat, tiny, vexe, obj]
*  --optimize             (Default: False) Enable optimizations
*  -p, --pplevel          (Default: 1) Preprocessing Level
*  --pc                   (Default: 1) Parallel Compilation threads
*  -z, --optimizelevel    (Default: 0) Optimizations Level
*  --Werror               (Default: False) Warn as error
*  --Wall                 (Default: False) Warn all
*  --W                    (Default: False) Enable Warnings.
*  -i, --include          Include directory.
*  --sym                  Preprocessor Symbols.
*  -l, --library          Object files directory.
*  -s, --source           Required. Source files.
*  -a, --asm              Required. Output assembly file
*  --boot                 (Default: False) Bootloader
*  --int                  (Default: False) Interrupts definition
*  -o, --out              Required. Output files list.
*  --flow                 (Default: False) Do flow analysis
*  --help                 Display this help screen.

## Limits
* Unknown bugs may appear
* No preprocessor
* Some compiler options are not supported currently (but are reserved)
* Only 16 bits 8086 and up is supported
* A good optimizer
* Maybe a rewrite to output a prefectly optimized code
