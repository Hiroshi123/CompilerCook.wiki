So far, each AST(Abstract syntax tree) of an language is written with my hands.

But, to let accomplish code generation namely from AST to CST(Concrete Syntax Tree), 

one step abstraction which generates each parser and each inverse-parser(AST -> CST) is rather suitable considering synmetical structure between (CST <-> AST )

Parsing BNF like yacc | bison and generates a pair of (parser,inv-parser) is good.
Since I have never visited any introduction about this topic on any web resource, I will note it down over here.

How can you do that?

let's have an example BNF. 

```
<A> ::= <B> "+" <C>
<B> ::= [0-9]
<C> ::= [a-z]+
```

For instance, 
1 + a, 21 + b is recognised.

## parser generation(CST -> AST)

As of parser generation,
it consists of two parts,

1. data generation 
2. function generation

#### data generation
Basically, all of non-terminal signature such as not only <A> but <B> & <C> is converted to 
data type in Haskell.

for instance, you have following set of data

```

data A = A' B C 
# note there is no concrete syntax information like "+"
data B = B' Bs
data C = C' Bs

type Bs = BS.Bytestring

```

Note seemingly terminal signature is defined by "data" with constructor as long as they are going to be matched with a literal.

#### function generation

They must be converted from literal where you need to set parser function.

```

f1 :: Parser A
f1 = f2 >== (\x1 -> (char "+") **> f3 >== (\x2 -> r' (A' x1 x2)))

f2 :: Parser B
f2 = num >== (\x1 -> r' (B x1))

f3 :: Parser C
f3 = letters >== (\x1 -> r' (C x1))

```

## code generation(AST -> CST)

Original code (for instance "1 + a") should be generated from 

AST like

```
x :: A
x = A' (B' "1") "+" (C' "a")
```

function which generates code generation should be function which collects all of literal on AST.

```

f1 :: A -> ByteString
f1 (A' b c) = (f2 b) (+++) "+" (+++) (f3 c)

f2 :: B -> ByteString
f2 (B' l) = l

f3 :: C -> ByteString
f3 (C' l) = l

(+++) a b = BS.append a b

```

that means, if you find a literal as a terminal signature, it is able to return a literal. 
Tree is traversed by post-order manner, and leaf node will concatenate each child node which had been assembled.
 
