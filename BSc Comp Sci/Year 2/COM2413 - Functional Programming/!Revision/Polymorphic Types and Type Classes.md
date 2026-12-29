
#### Polymorphic Types
In some cases, you would want to write a function to operate on a variety of data types.

Option 1 is to rewrite the function, specifying different types in the function type definition, this part: `func_name :: param_type_1 -> param_type_2 -> ... -> return_type`.

Or, option 2, the much preferred option, is to use polymorphic types. This is very similar to generic programming in OOP. You can use a placeholder variable to represent a data type.

To demonstrate this concept, I am going to use the insert function as an example:

```Haskell
insert p (x:xs)
    | p < x     = p : x : xs
    | otherwise = x : insert p xs
insert p []
    = [p]
```

You could rewrite the insert function multiple times with the following function types, for example:

```Haskell
insert :: int -> [int] -> [int]

insert :: float -> [float] -> [float]
```

Instead, we would write the function normally and its polymorphic type as follows:

```Haskell
insert :: a -> [a] -> [a]
```

You may notice that all the parameters and the return type is of the same type. This makes sense because you can only insert an element into a list of the same type, which yields a list of the same type.


#### Type Class Constraints
You might think you can now simply use polymorphic types on every function without a single worry. However, this wouldn't make sense for a function such as the total or sum function:

```Haskell
sum :: [a] -> a
sum (x:xs)
	= x + (sum xs)
sum []
	= 0
```

In this case, it wouldn't make sense for the sum function to allow for the data types string, char or Boolean.

So, we must impose some form of constraint on what data types our function allows. This is where type class constraints come in.

Before we specify the types of our parameters and return value, we specify the constraint our types must follow:

```Haskell
sum :: Num a => [a] -> a 
```

This function type says:
 - The type parameter `a` must be a `Num`, an integer or floating-point number.
 - The function takes a parameter which is a list of type `a`, and returns a value of type a.

Since functional programming doesn't have classes and objects, you may wonder why they are called "type classes". The term "type classes" refers to the family (class) of types; e.g., the data type `int` falls under the data type classes `Ord`, `Num`, `Integral`, `Eq`, etc.

Below is the revised version of the insert function, using the new type class constraints:

```Haskell
insert :: Ord a => a -> [a] -> [a]
insert p (x:xs)
    | p < x     = p : x : xs
    | otherwise = x : insert p xs
insert p []
    = [p]
```

The `Ord` type class means that values of type `a` must be able to be ordered. For example, the data type `bool` is NOT part of the `Ord` type class because, ask yourself this, is `true` less than or greater than `false`? No one knows; hence, values of type `boolean` cannot be ordered.
