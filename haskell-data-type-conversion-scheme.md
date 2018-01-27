Let's have a "Haskell data type" and have a try to let it c++ , java template class. 


Extended BNF expression for Haskell data type is 

```

<Data-Declaration> ::= <Left> (<Right>)? 

<Left> ::= <Type-Constructor> <Type-parameter>

<Type-Constructor> ::= [A-Z] (a-z)*

<Type-Parameter>   ::= (a-z)+

<Right> ::= <Assign> <Data-Constructor> ( <Type-Parameter> | <Type-Constructor> )*

<Assign> ::= "="

```


