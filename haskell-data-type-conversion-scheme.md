Let's have a "Haskell data type" and have a try to let it c++ , java template class. 
Of course, it is not straightforward conversion as I describe as my below explanation. 
But, it is interesting as a work to find hypothetical corresponding.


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

## data A a = A' a B C 

(And' 
   # left
  ( And' ( Literal "data" ) ( Term' (Type-parameter "a")) )  
   # right
  ( And' ( (Literal "=") (Term' (Data-Constructor) ) 
        ( Term' (Type-parameter "a")) ( (Term (Type-Constructor "B")) (Term (Type-Constructor "C"))) ) 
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

After having this, parser which are generated will let one of expression which can be recognised an AST for haskell algebraic data type where you replace any type-constructors for AST to generated data type.

After having parser, semantic analysis will be introduced. 
For instance, it will check type parameter correspondence, type constructor existance on left side of assignment, and non-duplication of data-constructor . 

what we want to do is let them template object over here in c++.

```

enum class C 
{
   C1 , C2 ;
};

class B 
{
  C* ptrC;
  f1(C* ptrC){return self};
};

enum class D
{
   D';
};

template<typename T>
class A 
{ 
   B* ptrB;
   T v1; 
   D* ptrD;
};


```

