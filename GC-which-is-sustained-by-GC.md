GC algorithm is not interesting if you just literally follow bunch of lines provided from a book whose implementation is written on an imperative languages like C.

This page is more elegant way of seeing how garbage collector works with a nicer data structure sacrificing its performance. 

Let us see memory is just a tree. 

```
data MemTree = MemTree' MemTree MemTree 
             | Edge' Word8
```

Number of constructors till you reach to the bottom element is the number of bits that this memory can contain. 

For instance, following data can contain ```8bit * 2 = 16bit``` on it where minimum unit of data is 8bit & machine bit is just 1bit which is equivalent to number of corresponding constructors (=MemTree')

```
mem :: MemTree
mem = MemTree' (Edge' 0x00) (Edge 0x01)
```

If you would like to have a memory address on a data which in on a leaf, you can just trace how the path from the top of the tree till the leaf is constructed with a following function. 

```

Hash (Address,Variable)

data Path = Left | Right 
   deriving (Enum)

type _Data    = [Word8]
type Address  = [Left,Right,Left]

-- a function which search data from a given address
search :: MemTree -> Address -> _Data
search (Edge' d) [a] = d
search (MemTree' l r) [adrH:adrT] = 
   case (head adr) of 
      Left  -> search l adrT
      Right -> search r adrT

```

For instance, if you want to know where is your memory address of variable "a" given a prior expression "int a = 3;", you are going to check symbol table which maps variable name & Address, and search data from an examined address. 

So far,

* A path on a binary tree from top to bottom will be address (and pointer is going to be adhered with it).
* Bottom element which can be contained on a leaf will be 8bit followed by the convention of computer architecture, and data more than 1 bit is expressed with the combination with them. 

Let us suppose you have an expression ```char a = 'a';``` which needs to be stored on a memory & your memory can hold as many as 32 bits. do you construct a very deep tree stretching one of its branch and store a data on the edge of it? which sounds not a good idea when you have sparse data on an initial stage of your heap memory construction. To prevent this absurd construction, you can just omit the path to the edge, in this case 32-1 = 31bit is going to be assumed to be between and edge node which holds data and the path which corresponds address.

Note that address is still lengthened as 32 bits but the last nth 0 is going to be omitted, in this case 31bit.
If you add another data, a node is going to be inserted and it means allocation. 
Conversely, branch removal means deallocation. 

When you deallocate some parts of memory, a branch of the tree is pruned & you do not need to have a chain between each memory like a free-list as next insertion will automatically detect there is no elements under this node which allows you to allocate some part of it. 

How can you mark reference which no longer needs to be saved? 
1st, it is when 

