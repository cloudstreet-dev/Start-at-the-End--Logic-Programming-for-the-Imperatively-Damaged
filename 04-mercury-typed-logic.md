# Chapter 4: Mercury: Prolog Goes to Type School

## When Haskell and Prolog Had a Baby

Mercury is what happens when you look at Prolog and think, "This is great, but what if we knew what we were doing *before* runtime?" Created in 1995 at the University of Melbourne (hence the name—Melbourne Mercury), it takes Prolog's logic programming and adds:

- Static typing (strong like Haskell)
- Mode declarations (knowing which arguments are inputs vs outputs)
- Determinism declarations (promising how many solutions you'll produce)
- Purity (no sneaky side effects without permission)

If Prolog is the free-spirited artist, Mercury is the engineer with a clipboard and safety goggles.

## The Price of Admission: Declarations

In Prolog, you just start writing predicates. In Mercury, you need to tell it your intentions first:

```mercury
:- pred parent(person::in, person::in) is semidet.
parent(tom, sally).
parent(tom, bob).
parent(sally, john).

:- pred grandparent(person::in, person::out) is nondet.
grandparent(X, Z) :- parent(X, Y), parent(Y, Z).
```

Those declarations before each predicate? That's Mercury making you promise:
- What types you're working with
- Which arguments are inputs (::in) vs outputs (::out)
- How many solutions you might produce (semidet, nondet, etc.)

It's like signing a contract with the compiler. Break it, and Mercury won't even compile.

## Types: No More "Oops, That Was a String"

Mercury's type system is ML-style, like Haskell or OCaml:

```mercury
:- type person
    --->    person(
                name    :: string,
                age     :: int,
                job     :: job
            ).

:- type job
    --->    programmer
    ;       manager
    ;       designer
    ;       unemployed.

:- type list(T)
    --->    []
    ;       [T | list(T)].

:- type maybe(T)
    --->    yes(T)
    ;       no.
```

No more accidentally passing a banana where you expected a person. The compiler catches it.

## Modes: The Direction of Information Flow

This is Mercury's killer feature. Modes tell you whether an argument is:
- **in**: You must provide a value
- **out**: Mercury will give you a value
- **di**: Destructive input (consumed)
- **uo**: Unique output (freshly created)

```mercury
:- pred append(list(T)::in, list(T)::in, list(T)::out) is det.
append([], Ys, Ys).
append([X|Xs], Ys, [X|Zs]) :- append(Xs, Ys, Zs).

% This is deterministic (det) - exactly one solution
% Prolog's append works in multiple modes, but this Mercury version only works in one
```

But here's the magic—you can declare multiple modes for the same predicate:

```mercury
:- pred length(list(T), int).
:- mode length(in, out) is det.    % Normal: count list elements
:- mode length(in, in) is semidet.  % Check: is length correct?
:- mode length(out, in) is multi.   % Generate: all lists of length N

length([], 0).
length([_|Xs], N) :-
    length(Xs, N0),
    N = N0 + 1.
```

One predicate, three different behaviors, all type-safe and mode-checked.

## Determinism: How Many Solutions?

Mercury makes you declare how many solutions your predicate might have:

- **det**: Exactly one solution (can't fail)
- **semidet**: Zero or one solution (might fail)
- **multi**: At least one solution (can't fail, might have many)
- **nondet**: Any number of solutions (might fail, might have many)
- **failure**: Always fails (zero solutions)
- **erroneous**: Throws an error (never returns)

```mercury
:- pred max(int::in, int::in, int::out) is det.
max(X, Y, Z) :-
    ( if X > Y then
        Z = X
    else
        Z = Y
    ).

:- pred member(T::out, list(T)::in) is nondet.
member(X, [X|_]).
member(X, [_|Xs]) :- member(X, Xs).

:- pred head(list(T)::in, T::out) is semidet.
head([H|_], H).
% No clause for empty list - might fail!
```

The compiler verifies these promises. Claim your predicate is det but it might fail? Compilation error. It's like having a proofreader for your logic.

## Functional Mercury: When Relations Aren't Enough

Sometimes you just want a function. Mercury's got you:

```mercury
:- func factorial(int) = int.
factorial(N) = Result :-
    ( if N =< 0 then
        Result = 1
    else
        Result = N * factorial(N - 1)
    ).

% Or more concisely:
:- func map(func(T) = U, list(T)) = list(U).
map(_, []) = [].
map(F, [X|Xs]) = [F(X) | map(F, Xs)].
```

Functions are just deterministic predicates with syntactic sugar. But that sugar is sweet.

## State Threading: Pure I/O Without Monads

Mercury handles I/O through state threading, using unique modes:

```mercury
:- pred main(io::di, io::uo) is det.
main(!IO) :-
    io.write_string("What's your name? ", !IO),
    io.read_line_as_string(Result, !IO),
    (
        Result = ok(Name),
        io.format("Hello, %s", [s(strip(Name))], !IO)
    ;
        Result = eof,
        io.write_string("Goodbye!\n", !IO)
    ;
        Result = error(Error),
        io.format("Error: %s\n", [s(error_message(Error))], !IO)
    ).
```

That `!IO` is syntactic sugar for threading the I/O state through. It expands to:

```mercury
main(IO0, IO) :-
    io.write_string("What's your name? ", IO0, IO1),
    io.read_line_as_string(Result, IO1, IO2),
    % ... and so on
```

Pure functional I/O without the monad tutorial. You're welcome.

## Higher-Order Predicates: First-Class Logic

Mercury supports higher-order predicates and functions:

```mercury
:- pred filter(pred(T)::in(pred(in) is semidet),
               list(T)::in, list(T)::out) is det.
filter(_, [], []).
filter(P, [X|Xs], Result) :-
    filter(P, Xs, Filtered),
    ( if P(X) then
        Result = [X|Filtered]
    else
        Result = Filtered
    ).

:- pred is_even(int::in) is semidet.
is_even(N) :- N mod 2 = 0.

% Usage:
filter(is_even, [1,2,3,4,5,6], Evens).
% Evens = [2,4,6]
```

Yes, you can pass predicates to predicates. Your logic just became composable.

## Type Classes: Polymorphism with Constraints

Mercury has Haskell-style type classes:

```mercury
:- typeclass eq(T) where [
    pred equal(T::in, T::in) is semidet
].

:- instance eq(int) where [
    equal(X, Y) :- X = Y
].

:- instance eq(list(T)) <= eq(T) where [
    equal([], []),
    equal([X|Xs], [Y|Ys]) :- equal(X, Y), equal(Xs, Ys)
].

:- pred remove_duplicates(list(T)::in, list(T)::out) is det <= eq(T).
remove_duplicates([], []).
remove_duplicates([X|Xs], Result) :-
    remove_duplicates(Xs, RestResult),
    ( if member_with_equality(X, RestResult) then
        Result = RestResult
    else
        Result = [X|RestResult]
    ).
```

Constraints on your polymorphism. Because sometimes, any type just won't do.

## The Power of Compile-Time Guarantees

Here's where Mercury shines. This won't compile:

```mercury
:- pred broken(int::in, int::out) is det.
broken(X, Y) :-
    ( if X > 0 then
        Y = X
    % Oops, forgot the else branch!
    ).
% Error: determinism declaration not satisfied
```

Neither will this:

```mercury
:- pred type_error(list(int)::in, int::out) is det.
type_error(List, Result) :-
    Result = append(List, 5).  % Can't append int to list!
% Error: type error
```

Or this:

```mercury
:- pred mode_error(int::out) is det.
mode_error(X) :-
    Y = X + 1,  % X isn't bound yet!
    X = 5.
% Error: mode error
```

These errors that would be runtime surprises in Prolog are compile-time catches in Mercury.

## Real Mercury: A Compiler in Mercury

Let's build a simple expression compiler to see Mercury in action:

```mercury
:- type expr
    --->    num(int)
    ;       var(string)
    ;       add(expr, expr)
    ;       mul(expr, expr)
    ;       let(string, expr, expr).

:- type instr
    --->    push(int)
    ;       load(string)
    ;       store(string)
    ;       iadd
    ;       imul.

:- type env == map(string, int).

:- pred compile(expr::in, env::in, list(instr)::out) is det.
compile(num(N), _, [push(N)]).
compile(var(Name), Env, [load(Name)]) :-
    ( if map.search(Env, Name, _) then
        true
    else
        error($pred, "undefined variable: " ++ Name)
    ).
compile(add(E1, E2), Env, Code) :-
    compile(E1, Env, Code1),
    compile(E2, Env, Code2),
    Code = Code1 ++ Code2 ++ [iadd].
compile(mul(E1, E2), Env, Code) :-
    compile(E1, Env, Code1),
    compile(E2, Env, Code2),
    Code = Code1 ++ Code2 ++ [imul].
compile(let(Name, Value, Body), Env, Code) :-
    compile(Value, Env, ValueCode),
    compile(Body, map.set(Env, Name, 0), BodyCode),
    Code = ValueCode ++ [store(Name)] ++ BodyCode.

% Example usage:
% compile(let("x", num(10), add(var("x"), num(5))), map.init, Code)
% Code = [push(10), store("x"), load("x"), push(5), iadd]
```

Type-safe, deterministic, and the compiler guarantees it handles all cases.

## When to Choose Mercury Over Prolog

Choose Mercury when you need:
- **Reliability**: Mission-critical systems that can't fail mysteriously
- **Performance**: Mercury compiles to efficient C, Java, or C#
- **Large codebases**: Types and modes make refactoring safe
- **Parallel execution**: Determinism annotations enable auto-parallelization
- **Integration**: Clean FFI to C, Java, .NET

Stay with Prolog when you need:
- **Rapid prototyping**: Skip the declarations, just explore
- **Meta-programming**: Mercury's purity makes some tricks harder
- **Dynamic predicates**: Mercury's predicates are static
- **Existing ecosystem**: Prolog has more libraries

## The Mercury Philosophy

Mercury embodies several principles:

1. **Make invalid states unrepresentable**: Use types to eliminate errors
2. **Explicit is better than implicit**: Declare your intentions
3. **Purity enables optimization**: No side effects means safe transformations
4. **Errors should be compile-time**: Runtime surprises are bad surprises

## Advanced Mercury Magic

### Uniqueness Types for Resource Management

```mercury
:- pred process_file(string::in, io::di, io::uo) is det.
process_file(Filename, !IO) :-
    io.open_input(Filename, OpenResult, !IO),
    (
        OpenResult = ok(Stream),
        process_stream(Stream, !IO),
        io.close_input(Stream, !IO)
    ;
        OpenResult = error(Error),
        io.format("Error: %s\n", [s(error_message(Error))], !IO)
    ).
```

The unique modes ensure you can't use a stream after closing it. Resource leaks become compile errors.

### Solver Types for Constraint Programming

```mercury
:- solver type fd_var
    where representation is int,
          constraint_store is list(constraint).

:- pred all_different(list(fd_var)::ia) is semidet.
:- pragma promise_pure(all_different/1).
```

Mercury can do constraint logic programming with type safety. Your constraints are checked at compile time.

## The Learning Curve

Let's be honest: Mercury is harder to learn than Prolog. The declarations feel like bureaucracy at first. But once you internalize them, they become a safety net. You're not fighting the compiler; you're pair programming with it.

```mercury
% Your first Mercury predicate feels like:
:- pred hello(string::in, string::out) is det.
hello(Name, Greeting) :-
    Greeting = "Hello, " ++ Name ++ "!".

% But eventually you're writing:
:- pred parse(list(token)::in, ast::out, list(error)::out) is det.
:- pred typecheck(ast::in, typed_ast::out) is semidet.
:- pred codegen(typed_ast::in, list(instruction)::out) is det.
```

And the compiler ensures they all fit together perfectly.

## Mercury in the Real World

Mercury powers:
- The G12 constraint solver
- Prince XML/HTML converter
- Mission Planner for Mars rovers
- The Mercury compiler itself (self-hosting since 1995!)

It's not as popular as Prolog, but where it's used, it's trusted with critical tasks.

## Your Turn: Thinking in Mercury

To think in Mercury:
1. **Think about types first**: What are you modeling?
2. **Consider information flow**: What's input? What's output?
3. **Count your solutions**: Will this always succeed? Might it fail?
4. **Preserve purity**: Side effects go through state threading
5. **Trust the compiler**: If it compiles, it probably works

## What's Next?

We've seen Prolog's freedom and Mercury's discipline. Next, we'll explore miniKanren—what happens when you strip logic programming down to its absolute essence and embed it in other languages. It's logic programming as a library, not a language, and it might just change how you think about embedding logic in your programs.

But before you go, appreciate what Mercury achieved: It took the beautiful ideas of logic programming and made them safe for production. It's proof that you can have your logical cake and type-check it too.