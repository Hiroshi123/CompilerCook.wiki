So far, each AST(Abstract syntax tree) of an language is written with my hands.

But, to let accomplish code generation namely from AST to CST(Concrete Syntax Tree), 

one step abstraction which generates each parser and each inverse-parser(AST -> CST) is rather suitable considering synmetical structure between (CST <-> AST )

Parsing BNF like yacc | bison and generates a pair of (parser,inv-parser) is good.
Since I have never visited any introduction about this topic, I will note it down over here.


How can you do that?

let's have an example BNF. 

<A> ::= <B> "+" <C>
<B> ::= [0-9]
<C> ::= [a-z]+

For instance, 
1 + a, 21 + b is re

