Let's have a "Haskell data type" and have a try to let it c++ , java template class. 


Extended BNF expression for Haskell data type is 

```

<Data-Declaration> ::= <Left> (<Right>)? 

<Left> ::= <Type-Constructor> <Type-parameter>

<Right> ::= <Assign> <Data-Constructor> ( <Type-Parameter> | <Type-Constructor> )*

<Assign> ::= "="

<Type-Constructor> ::= [A-Z] (a-z)*

<Type-Parameter>   ::= (a-z)+

```

We have 3 terminal signatures which are "Type-Constructor" & "Type-Parameter" & "Assign" .

Given a BNF abstract representation, 

following inputs which is the case that has no right side.

```
data A a
```

are converted to 

```
( And' ( Literal "data" ) ( Term' (Type-parameter)) )
```

Let us take a look at more. 

```
data A a = A' B C
data B = B' C 
data C = C1 | C2 
data D = D'
```

this is going to be converted to 

```

## data A a = A' B C

(And' 
   # left
  ( And' ( Literal "data" ) ( Term' (Type-parameter "a")) )  
   # right
  ( And' ( (Literal "=") (Term' (Data-Constructor) ) (Term (Type-Constructor "B")) (Term (Type-Constructor "C"))) 
)   

## data B = B' C 

(And' 
  # left
  ( Literal "data" )  
  # right
  ( And' ( (Literal "=") ( Data-Constructor' "B'" ) ) (Term (Type-Constructor "C"))  )
)

## data C = C1 | C2 

(And' 
  # left
  ( Literal "data" )  
  # right
  ( And' ( (Literal "=") ( Data-Constructor' "C'" ) ) (OR' C1 C2)  )
)

## data D = D' 

(And'
  # left
  ( Literal "data" )
  # right
  ( And' (Literal "=") ( Data-Constructor' "D'" ) )
)

```
