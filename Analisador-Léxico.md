### Problema 01

- [x] O analisador léxico foi feito visando o número máximo de matches. 

Lexema | Descrição
--------- | ------
Palavras reservadas    | const, var, struct, typedef, procedure, function, return, start, if, then, else, while, scan, print, int, float, bool, string, true, false, extends
Identificador |letra(letra ou digito ou _)*
Número   | (-)? Espaço* digito digito*(.digito (digito)*)?
Digito | [0-9]
Letra | [a-z] | [A-Z]
Op. Aritmético | +, - , * , / , ++ , --
Op. Relacional | != ,== , <, <= , > , >= ,=
Op. Lógico | !, && , (ou)
Delimitador de Comentário| // comentário de linha /* asudhaushdasd   */
Delimitador | ; ou , ou ( ou ) ou [ ou ] ou { ou } ou .
Cadeia de Caracteres| "(letra ou digito ou simbolo ou \")*"
Símbolo | ASCII de 32 a 126 (exceto ASCII 34)
Espaço | ASCII 9 ou ASCII 10 ou ASCII 13 ou ASCII 32


- [x] Tabela de erros. 

Lexema | Descrição
--------- | --------
Símbolo   | Símbilo invalido não presente na tabela ASCII ou presente mas nao tá na expressão regular ex: @,$,% e etc.
Letra  | Letra mal formada ex: á
Operador Lógico   | Operador mal formado ex: (& e "ou")
Cadeia de carácter  | Cadeia de carácter mal formado ex: "teste;)
Delimitador de Comentários  | Comentário mal formado ex : /* sadadasdasdqwe;
