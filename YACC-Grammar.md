`/*
Name    : VATU
Author  : Arsslen Idadi
Version : 2015

About :
ANSI-C variant.
*/

%token Minus
%token Minusminus
%token Exclam
%token Exclameq
%token Dollar
%token Percent
%token Amp
%token Ampamp
%token Ampeq
%token Lparen
%token Rparen
%token Times
%token Timeseq
%token Comma
%token Dot
%token Div
%token Diveq
%token Colon
%token Coloncolon
%token Semi
%token Question
%token At
%token Lbracket
%token Rbracket
%token Caret
%token Careteq
%token Lbrace
%token Pipe
%token Pipepipe
%token Pipeeq
%token Rbrace
%token Tilde
%token Tildegt
%token Plus
%token Plusplus
%token Pluseq
%token Lt
%token Lttilde
%token Ltlt
%token Ltlteq
%token Lteq
%token Ltgt
%token Eq
%token Minuseq
%token Eqeq
%token Gt
%token Minusgt
%token Gteq
%token Gtgt
%token Gtgteq
%token £
%token Aaa
%token Aad
%token Aam
%token Aas
%token Adc
%token Add
%token Ah
%token Al
%token Asm
%token Ax
%token Bh
%token Binaryliteral
%token Bl
%token Bool
%token Booleanliteral
%token Bp
%token Break
%token Bsf
%token Bsr
%token Bswap
%token Bt
%token Btc
%token Btr
%token Bx
%token Byt
%token Byte
%token Call
%token Case
%token Cbb
%token Cbw
%token Cdq
%token Ch
%token Charliteral
%token Cl
%token Clc
%token Cld
%token Cli
%token Cmc
%token Cmp
%token Cmps
%token Cmpsb
%token Cmpsd
%token Cmpsw
%token Cmpxchg
%token Const
%token Continue
%token Cs
%token Cwd
%token Cwde
%token Cx
%token Daa
%token Das
%token Db
%token Dd
%token Dec
%token Decliteral
%token Default
%token Df
%token Dh
%token Di
%token Div
%token Dl
%token Do
%token Dq
%token Ds
%token Dt
%token Dw
%token Dword
%token Dx
%token Else
%token Entry
%token Enum
%token Es
%token Extern
%token Far
%token For
%token Fs
%token Fword
%token Goto
%token Gs
%token Hexliteral
%token Id
%token Idiv
%token If
%token Imul
%token Inc
%token Ins
%token Insb
%token Insd
%token Insw
%token Int
%token Inter
%token Into
%token Iret
%token Ja
%token Jae
%token Jb
%token Jbe
%token Jc
%token Jcxz
%token Je
%token Jecxz
%token Jg
%token Jge
%token Jl
%token Jle
%token Jmp
%token Jna
%token Jnae
%token Jnb
%token Jnbe
%token Jnc
%token Jng
%token Jnge
%token Jnl
%token Jnle
%token Jno
%token Jnp
%token Jns
%token Jnz
%token Jo
%token Jp
%token Jpe
%token Jpo
%token Js
%token Jz
%token Lahf
%token Lds
%token Lea
%token Les
%token Lods
%token Lodsb
%token Lodsd
%token Lodsw
%token Loop
%token Loope
%token Loopne
%token Loopnz
%token Loopz
%token Mov
%token Movsb
%token Movsd
%token Movsw
%token Movzx
%token Mul
%token Namespace
%token Near
%token Neg
%token Next
%token Not
%token Nullliteral
%token Octliteral
%token Or
%token Outs
%token Outsb
%token Outsd
%token Outsw
%token Pop
%token Popa
%token Popad
%token Popfd
%token Proc
%token Push
%token Pushad
%token Pushf
%token Pushfd
%token Qword
%token Rcl
%token Rcr
%token Real
%token Real4
%token Real8
%token Ret
%token Retf
%token Retn
%token Return
%token Rol
%token Ror
%token Sahf
%token Sal
%token Sar
%token Sbyt
%token Sbyte
%token Scas
%token Scasb
%token Scasd
%token Scasw
%token Sdword
%token Seta
%token Setae
%token Setb
%token Setbe
%token Setc
%token Sete
%token Setg
%token Setge
%token Setl
%token Setle
%token Setna
%token Setnae
%token Setnb
%token Setnbe
%token Setnc
%token Setne
%token Setng
%token Setnge
%token Setnl
%token Setnle
%token Setno
%token Setnp
%token Setns
%token Setnz
%token Seto
%token Setp
%token Setpe
%token Setpo
%token Sets
%token Setz
%token Shl
%token Shr
%token Si
%token Sizeof
%token Sotsd
%token Sp
%token Ss
%token Static
%token Stc
%token Std
%token Sti
%token Stos
%token Stosb
%token Stosw
%token String
%token Stringliteral
%token Struct
%token Sub
%token Switch
%token Sword
%token Tbyte
%token Test
%token Typedef
%token Uint
%token Use
%token Void
%token While
%token Word
%token Xadd
%token Xchg
%token Xlat
%token Xor

%start globals

%%

import : USE ID SEMI 
       ;

imports : import 
        | import imports 
        ;

namespace : NAMESPACE ID SEMI 
          ;

globals : global globals 
        | 
        ;

global : decls 
       | namespace imports decls 
       | imports decls 
       | namespace decls 
       ;

decls : decl decls 
      | decl 
      ;

decl : func_decl 
     | func_proto 
     | struct_decl 
     | enum_decl 
     | var_decl 
     | typedef_decl 
     ;

func_proto : func_id LPAREN types RPAREN SEMI 
           | func_id LPAREN params RPAREN SEMI 
           | func_id LPAREN RPAREN SEMI 
           ;

func_decl : func_id LPAREN params RPAREN block 
          | func_id LPAREN RPAREN block 
          | ENTRY func_id LPAREN params RPAREN block 
          | ENTRY func_id LPAREN RPAREN block 
          ;

params : param COMMA params 
       | param 
       ;

param : CONST type ID 
      | type ID 
      ;

types : type COMMA types 
      | type 
      ;

func_id : type ID 
        | ID 
        ;

typedef_decl : TYPEDEF type ID SEMI 
             ;

struct_decl : STRUCT ID LBRACE struct_def RBRACE SEMI 
            ;

struct_def : var_decl struct_def 
           | var_decl 
           ;

var_decl : mod type var var_list SEMI 
         | type var var_list SEMI 
         | mod var var_list SEMI 
         ;

var : ID array 
    | ID 
    | ID array EQ op_if 
    | ID EQ op_if 
    ;

array : LBRACKET expression RBRACKET 
      | LBRACKET RBRACKET 
      ;

var_list : COMMA var_item var_list 
         | 
         ;

var_item : pointers var 
         ;

mod : EXTERN 
    | STATIC 
    | CONST 
    ;

enum_decl : ENUM ID LBRACE enum_def RBRACE SEMI 
          ;

enum_def : enum_val COMMA enum_def 
         | enum_val 
         ;

enum_val : ID 
         | ID EQ OCTLITERAL 
         | ID EQ HEXLITERAL 
         | ID EQ DECLITERAL 
         ;

type : base pointers 
     ;

base : scalar 
     | STRUCT ID 
     | ENUM ID 
     | AT ID 
     ;

scalar : BYTE 
       | INT 
       | UINT 
       | SBYTE 
       | BOOL 
       | VOID 
       | STRING 
       ;

pointers : TIMES pointers 
         | 
         ;

statement : var_decl 
          | ID COLON 
          | IF LPAREN expression RPAREN statement 
          | IF LPAREN expression RPAREN then_stm ELSE statement 
          | WHILE LPAREN expression RPAREN statement 
          | FOR LPAREN arg SEMI arg SEMI arg RPAREN statement 
          | ASM LBRACE instructions RBRACE 
          | LOOP statement 
          | normal_stm 
          ;

then_stm : IF LPAREN expression RPAREN then_stm ELSE then_stm 
         | WHILE LPAREN expression RPAREN then_stm 
         | FOR LPAREN arg SEMI arg SEMI arg RPAREN then_stm 
         | normal_stm 
         ;

normal_stm : DO statement WHILE LPAREN expression RPAREN 
           | SWITCH LPAREN expression RPAREN LBRACE case_stms RBRACE 
           | block 
           | expression SEMI 
           | GOTO ID SEMI 
           | BREAK SEMI 
           | CONTINUE SEMI 
           | GOTO CASE DECLITERAL SEMI 
           | GOTO DEFAULT SEMI 
           | NEXT SEMI 
           | RETURN expression SEMI 
           | SEMI 
           ;

arg : expression 
    | 
    ;

case_stms : CASE value COLON stm_list case_stms 
          | DEFAULT COLON stm_list 
          | 
          ;

block : LBRACE stm_list RBRACE 
      ;

stm_list : statement stm_list 
         | 
         ;

expression : expression COMMA op_assign 
           | op_assign 
           ;

op_assign : op_if EQ op_assign 
          | op_if LTGT op_assign 
          | op_if PLUSEQ op_assign 
          | op_if MINUSEQ op_assign 
          | op_if TIMESEQ op_assign 
          | op_if DIVEQ op_assign 
          | op_if CARETEQ op_assign 
          | op_if AMPEQ op_assign 
          | op_if PIPEEQ op_assign 
          | op_if GTGTEQ op_assign 
          | op_if LTLTEQ op_assign 
          | op_if 
          ;

op_if : op_or QUESTION op_if COLON op_if 
      | op_or 
      ;

op_or : op_or PIPEPIPE op_and 
      | op_and 
      ;

op_and : op_and AMPAMP op_binor 
       | op_binor 
       ;

op_binor : op_binor PIPE op_binxor 
         | op_binxor 
         ;

op_binxor : op_binxor CARET op_binand 
          | op_binand 
          ;

op_binand : op_binand AMP op_equate 
          | op_equate 
          ;

op_equate : op_equate EQEQ op_nequal 
          | op_nequal 
          ;

op_nequal : op_nequal EXCLAMEQ op_compare 
          | op_compare 
          ;

op_compare : op_compare LT op_shift 
           | op_compare GT op_shift 
           | op_compare LTEQ op_shift 
           | op_compare GTEQ op_shift 
           | op_shift 
           ;

op_shift : op_shift LTLT op_add 
         | op_shift GTGT op_add 
         | op_shift TILDEGT op_add 
         | op_shift LTTILDE op_add 
         | op_add 
         ;

op_add : op_add PLUS op_mult 
       | op_add MINUS op_mult 
       | op_mult 
       ;

op_mult : op_mult TIMES op_unary 
        | op_mult DIV op_unary 
        | op_mult PERCENT op_unary 
        | op_unary 
        ;

op_unary : EXCLAM op_unary 
         | TILDE op_unary 
         | MINUS op_unary 
         | TIMES op_unary 
         | AMP op_unary 
         | PLUSPLUS op_unary 
         | MINUSMINUS op_unary 
         | £ op_unary 
         | DOLLAR op_unary 
         | op_pointer PLUSPLUS 
         | op_pointer MINUSMINUS 
         | LPAREN type RPAREN op_unary 
         | SIZEOF LPAREN type RPAREN 
         | SIZEOF LPAREN ID pointers RPAREN 
         | op_pointer 
         ;

op_pointer : op_pointer DOT value 
           | op_pointer MINUSGT value 
           | ID COLONCOLON value 
           | op_pointer LBRACKET expression RBRACKET 
           | value 
           ;

value : OCTLITERAL 
      | HEXLITERAL 
      | DECLITERAL 
      | STRINGLITERAL 
      | CHARLITERAL 
      | BINARYLITERAL 
      | BOOLEANLITERAL 
      | NULLLITERAL 
      | ID LPAREN expression RPAREN 
      | ID LPAREN RPAREN 
      | ID 
      | LPAREN expression RPAREN 
      | register 
      ;

register : AX 
         | BX 
         | CX 
         | DX 
         | SI 
         | DI 
         | SP 
         | BP 
         | CS 
         | DS 
         | ES 
         | FS 
         | GS 
         | SS 
         | AH 
         | AL 
         | BH 
         | BL 
         | CH 
         | CL 
         | DH 
         | DL 
         ;

opcodes : MOV 
        | CMP 
        | TEST 
        | PUSH 
        | POP 
        | IDIV 
        | INC 
        | DEC 
        | NEG 
        | MUL 
        | DIV 
        | IMUL 
        | NOT 
        | SETPO 
        | SETAE 
        | SETNLE 
        | SETC 
        | SETNO 
        | SETNB 
        | SETP 
        | SETNGE 
        | SETL 
        | SETGE 
        | SETPE 
        | SETNL 
        | SETNZ 
        | SETNE 
        | SETNC 
        | SETBE 
        | SETNP 
        | SETNS 
        | SETO 
        | SETNA 
        | SETNAE 
        | SETZ 
        | SETLE 
        | SETNBE 
        | SETS 
        | SETE 
        | SETB 
        | SETA 
        | SETG 
        | SETNG 
        | XCHG 
        | POPAD 
        | AAA 
        | POPA 
        | POPFD 
        | CWD 
        | LAHF 
        | PUSHAD 
        | PUSHF 
        | AAS 
        | BSWAP 
        | PUSHFD 
        | CBW 
        | CWDE 
        | XLAT 
        | AAM 
        | AAD 
        | CDQ 
        | DAA 
        | SAHF 
        | DAS 
        | INTO 
        | IRET 
        | CLC 
        | STC 
        | CMC 
        | CLD 
        | STD 
        | CLI 
        | STI 
        | MOVSB 
        | MOVSW 
        | MOVSD 
        | LODS 
        | LODSB 
        | LODSW 
        | LODSD 
        | STOS 
        | STOSB 
        | STOSW 
        | SOTSD 
        | SCAS 
        | SCASB 
        | SCASW 
        | SCASD 
        | CMPS 
        | CMPSB 
        | CMPSW 
        | CMPSD 
        | INSB 
        | INSW 
        | INSD 
        | OUTSB 
        | OUTSW 
        | OUTSD 
        | ADC 
        | ADD 
        | SUB 
        | CBB 
        | XOR 
        | OR 
        | JNBE 
        | JNZ 
        | JPO 
        | JZ 
        | JS 
        | LOOPNZ 
        | JGE 
        | JB 
        | JNB 
        | JO 
        | JP 
        | JNO 
        | JNL 
        | JNAE 
        | LOOPZ 
        | JMP 
        | JNP 
        | LOOP 
        | JL 
        | JCXZ 
        | JAE 
        | JNGE 
        | JA 
        | LOOPNE 
        | LOOPE 
        | JG 
        | JNLE 
        | JE 
        | JNC 
        | JC 
        | JNA 
        | JBE 
        | JLE 
        | JPE 
        | JNS 
        | JECXZ 
        | JNG 
        | MOVZX 
        | BSF 
        | BSR 
        | LES 
        | LEA 
        | LDS 
        | INS 
        | OUTS 
        | XADD 
        | CMPXCHG 
        | SHL 
        | SHR 
        | ROR 
        | ROL 
        | RCL 
        | SAL 
        | RCR 
        | SAR 
        | BTR 
        | BT 
        | BTC 
        | CALL 
        | INTER 
        | RETN 
        | RET 
        | RETF 
        | BYT 
        | SBYT 
        | DB 
        | WORD 
        | SWORD 
        | DW 
        | DWORD 
        | SDWORD 
        | DD 
        | FWORD 
        | DF 
        | QWORD 
        | DQ 
        | TBYTE 
        | DT 
        | REAL4 
        | REAL8 
        | REAL 
        | FAR 
        | NEAR 
        | PROC 
        ;

operand : register 
        | DECLITERAL 
        | HEXLITERAL 
        | STRINGLITERAL 
        ;

operands : operand COMMA operands 
         | operand 
         ;

instruction : opcodes SEMI 
            | opcodes operands SEMI 
            ;

instructions : instruction instructions 
             | 
             ;

 `

