grammar Coasm;
    2
    3 prog: (line)*;
    4
~   5 line: (directive | label | label? instruction) line_comment?;
    6
~   7 label: ident ':';
    8
    9 internal_id: TID | PC;
   10
   11 directive:
   12         asm_directive
   13         | mem_directive
   14         | extend_mem_directive
   15         | reg_directive
   16         | section_directive
   17         | link_directive;
   18
   19 asm_directive:
   20         kernel_directive
   21         | decl_directive
   22         | inst_directive
   23         | align_directive
   24         | size_directive
   25         | ident_directive
   26         | alias_directive;
   27
   28 kernel_directive:
~  29         START_KERNEL ident
   30         | KERNEL_ARG
   31         | KERNEL_INFO
   32         | kernel_option_item
   33         | END_KERNEL;
   34
   35 kernel_option_item:
   36         KCONTROL_OPTION_KEY DIGIT
   37         | KRESOURCE_OPTION_KEY DIGIT
   38         | KMODE_OPTION_KEY DIGIT
   39         | KEXTRA_OPTION_KEY DIGIT
   40         ;
   41
   42 KCONTROL_OPTION_KEY: '.' C ( O N T R O L )? '.' NAME;
   43
   44 KRESOURCE_OPTION_KEY: '.' R ( E S O U R C E)? '.' NAME;
   45
   46 KMODE_OPTION_KEY: '.' M (O D E)? '.' NAME;
   47
   48 KEXTRA_OPTION_KEY: '.' E (X T R A)? '.' NAME;
   49
~  50 decl_directive: TYPE ident ',' (DECL_FUNC | DECL_OBJECT);
   51
   52 inst_directive: INST HEX_NUMBER;
   53
   54 align_directive: P2ALIGN number (',' number)*;
   55
~  56 size_directive: SIZE ident ',' alu_expr;
   57
   58 ident_directive: IDENT;
   59
~  60 alias_directive: ALIAS ident('[' DIGIT ']')? register_;
   61
~  62 mem_directive: MEM_SPACE DATA_TYPE ident('[' DIGIT ']')? data_expr_list? data_offset?;
   63
   64 extend_mem_directive:
   65         DATA_DIRECTIVE number
~  66         | MEM_SPACE ident ',' number ',' number;
   67
~  68 reg_directive: REG DATA_TYPE ident('[' DIGIT ']')? register_;
   69
   70 data_expr_list: number (',' number)*;
   71
   72 data_offset: '(' (DIGIT | HEX_NUMBER) ')';
   73
   74 number: DIGIT | HEX_NUMBER | FP_NUMBER;
   75
~  76 generic_reg: register_ | ident;
   77
   78 register_: sreg | vreg;
   79
   80 sreg: ('-' | '!')? (SREG | SREG_INDEX);
   81
   82 vreg: ('-' | '!')? (VREG | VREG_INDEX);
   83
   84 section_directive: section_name (',' section_modifier)*;
   85
   86 section_name: (PREDEF_SECTION | SECTION) PREDEF_SECTION? ('"'? '.' NAME '"'?)?;
   87
   88 section_modifier: ('#' | '@' | '"')? (NAME | DIGIT) '"'?;
   89
~  90 link_directive: EXTERN ident | VISIBLE ident;
   91
   92 instruction: alu_instr | cnvt_instr | control_instr | mem_instr;
   93
   94 alu_instr:
   95         VALU_1_OP generic_reg ',' alu_expr_list
   96         | VALU_2_OP generic_reg (',' generic_reg)? ',' alu_expr_list ('#' lop_imm)?
   97         | VALU_3_OP generic_reg ',' generic_reg ',' generic_reg ',' alu_expr_list ('#' lop_imm)?
   98         | VALU_3_MISC_OP generic_reg ',' (generic_reg | number) ',' (generic_reg | number) ',' (generic_reg | number) (',' generic_reg)? (',' number)?
   99         | VALU_CMP_OP generic_reg ',' generic_reg ',' alu_expr_list

99         | VALU_3_MISC_OP generic_reg ',' (generic_reg | number) ',' (generic_reg | number) ',' (generic_reg | number) (',' generic_reg)? (',' number)?
  100         | VALU_CMP_OP generic_reg ',' generic_reg ',' alu_expr_list
  101         | SALU_1_OP generic_reg ',' alu_expr_list ('#' lop_imm)?
  102         | SALU_2_OP generic_reg ',' generic_reg ',' alu_expr_list ('#' lop_imm)?
  103         | SALU_CMP_OP generic_reg ',' generic_reg ',' alu_expr_list;
  104
  105 alu_expr_list
  106         : register_
  107         | alu_expr (',' alu_expr)*
  108         | FP_NUMBER
  109         | HEX_NUMBER
  110         ;
  111
  112 alu_expr
  113         : alu_multiply_expr (SIGN alu_multiply_expr)*
  114         ;
  115
  116 alu_multiply_expr
  117         : alu_argument (MSIGN alu_argument)*
  118         ;
  119
  120 alu_argument
~ 121         : DIGIT | ident | internal_id
  122         | '(' alu_expr ')'
  123         ;
  124
  125 lop_imm
  126         : DIGIT | HEX_NUMBER
  127         ;
  128
  129 cnvt_instr: (VALU_CNVT_OP | SALU_CNVT_OP) generic_reg ',' generic_reg;
  130
  131 control_instr: salu_control_instr | simt_control_instr;
  132
  133 salu_control_instr:
~ 134         SALU_CONTROL_0_OP
  135         | SALU_WAIT_OP wait_expr (',' wait_expr)*
  136         | SALU_BR_OP generic_reg (',' alu_expr_list)?
  137         | SALU_BR_UNCOND_OP alu_expr_list
  138         | SALU_CALL_OP generic_reg ',' alu_expr_list
  139         | SALU_CONTROL_PC_OP generic_reg
  140         | SALU_CTRL_BLKSYN number ',' alu_expr_list
  141         | SALU_CTRL_TRAP number
  142         | SALU_CTRL_SEND_MSG number ',' alu_expr_list;
  143
  144 wait_expr: WAIT_TYPE ('(' DIGIT ')')?;
  145
  146 simt_control_instr:
  147         SIMT_COND_OP generic_reg ',' alu_expr_list
  148         | SIMT_UNCOND_OP alu_expr_list
  149         | SIMT_MISC_OP;
  150
  151 mem_instr:
~ 152     VMEM_OP (vreg | ident | mem_expr_list) ',' mem_expr_list '@'mem_base
~ 153         | SMEM_OP (sreg | ident) ',' mem_expr_list '@'mem_base
~ 154         | SMEM_EXT_OP (sreg | ident)
~ 155         | TSM_OP (vreg | ident | mem_expr_list) ',' mem_expr_list;
  156
  157 mem_expr_list: '[' mem_expr (SIGN mem_expr)* ']';
  158
  159 mem_expr: mem_off | mem_idx_expr;
  160
~ 161 mem_off: DIGIT | HEX_NUMBER | ident | sreg | vreg;
  162
  163 mem_idx_expr: mem_idx MSIGN mem_stride;
  164
~ 165 mem_idx: vreg | ident | TID | ('(' (vreg | ident) SIGN TID ')');
  166
  167 mem_stride: DIGIT | HEX_NUMBER;
  168
~ 169 mem_base: register_ | ident;
  170
  171 VMEM_OP:
~ 172     V M E M '.' ( ATM_OP | LDST_OP ) DATA_TYPE MODIFIER*;
  173
  174 SMEM_OP:
~ 175     S M E M '.' ( ATM_OP | LDST_OP ) DATA_TYPE MODIFIER*;
  176
  177 SMEM_EXT_OP:
  178         S M E M '.' G E T OP_SP T I M E;
  179
  180 TSM_OP:
~ 181     T S M '.' ( ATM_OP | LDST_OP ) DATA_TYPE MODIFIER*;
  182
  183 fragment ATM_OP:
  184     A T M '.' (
  185       A D D
  186     | S U B
  187         | M I N
  188         | M A X
  189         | A N D
  190         | O R
  191         | X O R
  192         | I N C
  193         | D E C
  194         | S W A P
~ 195         | C A S ) ATM_MOD?;

fragment LDST_OP: ( L D | S T ) ('.' T S M)? LDST_MOD* ('.' B U L K)?;
+ 198
+ 199 fragment MODIFIER: ATM_MOD | LDST_MOD;
+ 200
+ 201 fragment ATM_MOD: '.' (R D C | R T N);
+ 202
+ 203 fragment LDST_MOD: '.' (K P ('0' .. '5') | G A);
  204
  205 ALIAS: '.' A L I A S;
  206 REG: '.' R E G;
  207
  208 TID: '%' T I D;
  209 PC: '%' P C;
  210
  211 VREG: V R (E G)? DIGIT;
  212
  213 VREG_INDEX: V R (E G)? '[' DIGIT ':' DIGIT ']';
  214
  215 SREG: S R (E G)? DIGIT;
  216
  217 SREG_INDEX: S R (E G)? '[' DIGIT ':' DIGIT ']';
  218
+ 219 comment: COMMENT;
+ 220 line_comment: LINE_COMMENT;
+ 221
  222 VALU_1_OP:
  223         V '.' (
  224                 (
  225                         (
  226                                 M O V
  227                                 | N O T
  228                                 | B C N T
  229                                 | B R E V
  230                                 | B L Z D
  231                                 | A B S
  232                                 | T R U N C
  233                                 | F R A C T
  234                                 | F L O O R
  235                                 | C E I L
  236                                 | R N D
  237                                 | S I N
  238                                 | C O S
  239                                 | L O G '2'
  240                                 | E X P '2'
  241                                 | R C P
  242                                 | S Q R T
  243                                 | R S Q
  244                                 | T A N H
  245                                 | S G M D
  246                                 | M A T OP_SP T R A N S
  247                         ) DATA_TYPE
  248                 )
  249                 | T I D OP_SP I N I T
  250         );
  251
  252 VALU_2_OP:
  253         V '.' (
  254                 (A D D ('.' C O)? ('.' C I)? DATA_TYPE)
  255                 | (M U L W DATA_TYPE DATA_TYPE)
  256                 | ((M U L | M U L H) DATA_TYPE DATA_TYPE?)
  257                 | (
  258                         (
  259                                 M I N
  260                                 | M A X
  261                                 | M U L L
  262                                 | A N D
  263                                 | O R
  264                                 | X O R
  265                                 | L O P
  266                                 | S H R L
  267                                 | S H R A
  268                                 | S H L L
  269                                 | P C N V T
  270                         ) DATA_TYPE
  271
  272                 )
  273                 | (
  274                         M O V OP_SP (
  275                                 S '2' V
  276                                 | V '2' S
  277                                 | V '2' S OP_SP H W R E G
  278                                 | W OP_SP M S K
  279                         )
  280                 )
  281                 | (
  282                         R E D OP_SP (
  283                                 A D D
  284                                 | M I N
  285                                 | M A X
  286                                 | A N D
  287                                 | O R
  288                                 | X O R
  289                         ) DATA_TYPE
  290                 ) );


                ) );
  291
  292 VALU_3_OP:
  293         V '.' (
  294                 ((M A D L | M A D H | M A D W) DATA_TYPE DATA_TYPE?)
  295                 | ((F M A | L O P '3') DATA_TYPE)
  296                 | (P C N V T DATA_TYPE DATA_TYPE)
  297                 | (B Y T E OP_SP P R M T DATA_TYPE)
  298                 | (M M A DATA_TYPE DATA_TYPE)
  299         );
  300
  301 VALU_3_MISC_OP:
  302         V '.' (
  303                 (S H U F F L E OP_SP (U P | D O W N | B F L Y | I D X))
  304                 | B F E
  305                 | B F I
  306                 | C S E L
  307                 | M M A OP_SP S
  308         ) DATA_TYPE DATA_TYPE?;
  309
  310 SALU_1_OP:
  311         (S '.' (M O V | N O T | B C N T | B R E V | B L Z D | A B S) DATA_TYPE)
  312         | (S '.' L O P OP_SP E M S K)
  313         | (S '.' R E A D OP_SP H W R E G);
  314
  315 SALU_2_OP:
  316         S '.' (
  317                 (A D D ('.' C O)? ('.' C I)? DATA_TYPE)
  318                 | (M U L W DATA_TYPE DATA_TYPE)
  319                 | (
  320                         (
  321                                 M I N
  322                                 | M A X
  323                                 | M U L
  324                                 | M U L L
  325                                 | M U L H
  326                                 | A N D
  327                                 | O R
  328                                 | X O R
  329                                 | L O P
  330                                 | S H R L
  331                                 | S H R A
  332                                 | S H L L
  333                                 | B F E
  334                                 | B F I
  335                                 | C S E L
  336                         ) DATA_TYPE
  337                 )
  338         );
  339
  340 VALU_CNVT_OP: V '.' C N V T DATA_TYPE DATA_TYPE;
  341
  342 SALU_CNVT_OP: S '.' C N V T DATA_TYPE DATA_TYPE;
  343
  344 VALU_CMP_OP:
  345         V '.' (C M P | U C M P) CMP_FMT DATA_TYPE;
  346
  347 SALU_CMP_OP:
  348         S '.' C M P CMP_FMT DATA_TYPE;
  349
  350 SALU_CONTROL_0_OP:
  351         S '.' (N O P | E X I T)
  352         ;
  353
  354 SALU_WAIT_OP:
  355         S '.' W A I T
  356         ;
  357
  358 SALU_BR_OP: S '.' C B R '.' BR_COND;
  359
  360 SALU_BR_UNCOND_OP: S '.' C B R;
  361
  362 SALU_CALL_OP:
  363         S '.' (C A L L | L C A L L | S A V E P C)
  364         ;
  365
  366 SALU_CONTROL_PC_OP:
  367         S '.' (R T N | J U M P | R F T)
  368         ;
  369
  370 SALU_CTRL_TRAP: S '.' T R A P;
  371
  372 SALU_CTRL_SEND_MSG: S '.' S E N D OP_SP M S G;
  373
  374 SALU_CTRL_BLKSYN: S '.' B L K S Y N ('.' N B)?;
  375
  376 SIMT_COND_OP: S I M T OP_SP (A | R) C B R OP_SP (C | N);
  377
  378 SIMT_UNCOND_OP:
  379         S I M T OP_SP ((A | R) C B R OP_SP T | W A R P S Y N C);
  380
  381 SIMT_MISC_OP: S I M T OP_SP (Y I E L D | E X I T);
  382
  383 WAIT_TYPE:
  384         ((S M E M | V M E M | T S M) '_' (L D)? (S T)? ('_' T S M)?)
  385         | (V L D | V S T | S L D | S S T | T S M | V T S M) C N T
  386         | (C O M M I T OP_SP G R O U P);

fragment BR_COND: A O | A Z | N Z;
  389
  390 COMMENT:   '/*' .*? '*/' -> skip;
  391
  392 LINE_COMMENT: (';' | '//') ~ [\r\n]* -> skip;
  393
+ 394 // ID  : IDNAME;
+ 395
+ 396 ident : NAME;
+ 397
  398 fragment IDNAME: (H_PREFIX | L_PREFIX)? [_a-zA-Z] [a-zA-Z0-9._@-]*;
  399
  400 NAME: (H_PREFIX | L_PREFIX)? [_a-zA-Z] [a-zA-Z0-9._@-]*;
_ 401
  402 fragment H_PREFIX: '.' H (I D D E N)? '.';
  403
  404 fragment L_PREFIX: '.' L F U N C;
  405
  406 MEM_SPACE: '.' (SHARED | GLOBAL);
  407
  408 DATA_DIRECTIVE: '.' (ZERO | BYTE | SHORT | LONG | QUAD);
  409
  410 START_KERNEL: '.' KERNEL;
  411
  412 KERNEL_ARG: '.' KERNEL '_' A R G;
  413
  414 KERNEL_INFO: '.' KERNEL '_' I N F O;
  415
  416 END_KERNEL: '.' E N D '_' KERNEL;
  417
  418 fragment CMP_FMT: '.' (O | U)? ( E Q | L T | G T | L E | G E | N E | (F P OP_SP C L A S S));
  419
  420 DATA_TYPE:
  421         '.' (
  422                 ((I | U | B) ('32' | '24' | '64'))
  423                 | ((F | (T F)) '32')
  424                 | ((I | U | B | F | (B F)) '16' (X '2')?)
  425                 | ((I | U | B) '8' (X '2')?)
  426                 | (B '32' X ('2' | '4' | '8' | '16'))
  427         ) ('*')?;
  428
  429 DIGIT: ('-')?('0' .. '9')+;
  430
  431 HEX_NUMBER: ('0' X) [0-9a-fA-F]+;
  432
  433 SIGN: '+' | '-';
  434
  435 MSIGN: '*' | '/';
_ 436
  437 WS: [ \t\r\n\u000C]+ -> skip;
  438
  439 TODO: T O D O;
  440
  441 fragment SHARED: S H A R E D;
  442
  443 fragment GLOBAL: G L O B A L;
  444
  445 fragment ZERO: Z E R O;
  446
  447 fragment BYTE: B Y T E;
  448
  449 fragment SHORT: S H O R T;
  450
  451 fragment LONG: L O N G;
  452
  453 fragment QUAD: Q U A D;
  454
  455 TYPE: '.' T Y P E;
  456
  457 INST: '.' I N S T;
  458
  459 P2ALIGN: '.' P '2' A L I G N (W | L)?;
  460
  461 SIZE: '.' S I Z E;
  462
  463 FUNC_END: '.' L F U N C '_' E N D ('0' .. '9')+;
  464
  465 IDENT: '.ident' ~ [\r\n]* -> skip;
  466
  467 DECL_FUNC: '@function';
  468
  469 DECL_OBJECT: '@object';
  470
  471 FP_NUMBER: ('-')?(('0' .. '9')+ '.' ('0' .. '9')* Exponent?
  472         | '.' ('0' .. '9')+ Exponent?
  473         | ('0' .. '9')+ Exponent);
  474
  475 EXTERN: '.' E X T E R N;
  476
  477 VISIBLE: '.' (V I S I B L E | G L O B L | W E A K);
  478
  479 PREDEF_SECTION: '.' B S S | '.' (R O)? D A T A | '.' T E X T;
  480
  481 SECTION: '.' S E C T I O N;
  482
  483 fragment OP_SP: ('.' | '_');
  484
  485 fragment KERNEL: K E R N E L;

fragment KERNEL: K E R N E L;
  486
  487 fragment Exponent: ('e' | 'E') ('+' | '-')? ('0' .. '9')+;
  488
  489 fragment A: ('a' | 'A');
  490
  491 fragment B: ('b' | 'B');
  492
  493 fragment C: ('c' | 'C');
  494
  495 fragment D: ('d' | 'D');
  496
  497 fragment E: ('e' | 'E');
  498
  499 fragment F: ('f' | 'F');
  500
  501 fragment G: ('g' | 'G');
  502
  503 fragment H: ('h' | 'H');
  504
  505 fragment I: ('i' | 'I');
  506
  507 fragment J: ('j' | 'J');
  508
  509 fragment K: ('k' | 'K');
  510
  511 fragment L: ('l' | 'L');
  512
  513 fragment M: ('m' | 'M');
  514
  515 fragment N: ('n' | 'N');
  516
  517 fragment O: ('o' | 'O');
  518
  519 fragment P: ('p' | 'P');
  520
  521 fragment Q: ('q' | 'Q');
  522
  523 fragment R: ('r' | 'R');
  524
  525 fragment S: ('s' | 'S');
  526
  527 fragment T: ('t' | 'T');
  528
  529 fragment U: ('u' | 'U');
  530
  531 fragment V: ('v' | 'V');
  532
  533 fragment W: ('w' | 'W');
  534
  535 fragment X: ('x' | 'X');
  536
  537 fragment Y: ('y' | 'Y');
  538
  539 fragment Z: ('z' | 'Z');