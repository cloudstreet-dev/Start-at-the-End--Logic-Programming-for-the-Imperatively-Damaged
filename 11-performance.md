# Chapter 11: Performance and Optimization

## The Uncomfortable Truth

Let's be honest: Logic programming will never beat hand-tuned C for raw performance. If you're doing high-frequency trading or rendering 3D graphics, close this book and go write assembly.

But for the other 99% of problems, logic programming can be fast enough—if you know the tricks. This chapter is about making your logic programs performant without sacrificing your sanity or the elegance that brought you here.

## Understanding the Cost Model

Before optimizing, understand what's expensive:

### Expensive Operations
```prolog
% Backtracking - O(exponential) in worst case
bad_path(X, Y) :- edge(X, Z), bad_path(Z, Y).

% List appending - O(n)
bad_append([], L, L).
bad_append([H|T], L, [H|R]) :- bad_append(T, L, R).

% Repeated computation
fibonacci(0, 0).
fibonacci(1, 1).
fibonacci(N, F) :-
    N > 1,
    N1 is N - 1, fibonacci(N1, F1),
    N2 is N - 2, fibonacci(N2, F2),  % Recalculates everything!
    F is F1 + F2.
```

### Cheap Operations
```prolog
% Unification - O(1) usually
cheap_unify(X, Y) :- X = Y.

% Head/tail list operations - O(1)
cheap_list([H|T], H, T).

% Arithmetic with instantiated variables - O(1)
cheap_math(X, Y) :- Y is X + 1.
```

## Strategy 1: Indexing (The Low-Hanging Fruit)

Most Prolog systems index on the first argument. Use this:

```prolog
% BAD: No indexing possible
person(name(john), age(30), job(programmer)).
person(name(jane), age(25), job(designer)).

% GOOD: First argument indexing
person(john, 30, programmer).
person(jane, 25, designer).

% BETTER: Multi-argument indexing (if supported)
:- index(person/3, [1, 3]).  % Index on 1st and 3rd arguments
```

For large datasets, this is the difference between O(n) and O(1) lookup:

```prolog
% With 10,000 facts, this is instant with indexing, painful without
?- person(john, Age, Job).
```

## Strategy 2: Cut (!): The Performance Sledgehammer

The cut prevents backtracking. Use it when you know you've found the only answer:

```prolog
% Without cut - searches all possibilities
max_slow(X, Y, X) :- X >= Y.
max_slow(X, Y, Y) :- Y > X.

% With cut - stops after finding answer
max_fast(X, Y, X) :- X >= Y, !.
max_fast(_, Y, Y).

% Benchmark with large numbers:
?- time(max_slow(999999, 999998, R)).
% 2 inferences, 0.000 CPU

?- time(max_fast(999999, 999998, R)).
% 1 inference, 0.000 CPU (50% fewer inferences!)
```

Green cuts (don't change meaning) vs Red cuts (change semantics):

```prolog
% Green cut - just optimization
member_check(X, [X|_]) :- !.
member_check(X, [_|T]) :- member_check(X, T).

% Red cut - changes behavior
first_or_default([H|_], H) :- !.
first_or_default(_, default).  % Only reached if list is empty
```

## Strategy 3: Tabling (Memoization for Logic Programming)

Tabling remembers previous computations:

```prolog
:- table fibonacci/2.

fibonacci(0, 0).
fibonacci(1, 1).
fibonacci(N, F) :-
    N > 1,
    N1 is N - 1, fibonacci(N1, F1),
    N2 is N - 2, fibonacci(N2, F2),
    F is F1 + F2.

% Without tabling: fibonacci(40) takes forever
% With tabling: fibonacci(40) is instant
```

More complex tabling example:

```prolog
:- table path/2.

% Finds all paths in a graph (even with cycles!)
path(X, Y) :- edge(X, Y).
path(X, Y) :- edge(X, Z), path(Z, Y).

% Without tabling: infinite loop on cycles
% With tabling: handles cycles correctly
```

## Strategy 4: Tail Recursion and Accumulators

Transform recursion to use accumulators:

```prolog
% Not tail recursive - stack overflow on large lists
sum_bad([], 0).
sum_bad([H|T], Sum) :-
    sum_bad(T, RestSum),
    Sum is RestSum + H.  % Addition happens after recursion

% Tail recursive with accumulator
sum_good(List, Sum) :-
    sum_good(List, 0, Sum).

sum_good([], Acc, Acc).
sum_good([H|T], Acc, Sum) :-
    NewAcc is Acc + H,
    sum_good(T, NewAcc, Sum).  % Recursion is last operation

% Benchmark (on typical systems):
?- numlist(1, 100000, List), time(sum_good(List, Sum)).
% Works fine

?- numlist(1, 100000, List), time(sum_bad(List, Sum)).
% May cause stack overflow on default stack size!
```

## Strategy 5: Difference Lists

For efficient list concatenation:

```prolog
% Normal lists - O(n) append
append_normal([], L, L).
append_normal([H|T], L, [H|R]) :- append_normal(T, L, R).

% Difference lists - O(1) append!
append_diff(A-B, B-C, A-C).

% Converting
normal_to_diff(List, List-[]).
diff_to_normal(A-[], A).

% Example: Building a list efficiently
build_list_slow(0, []).
build_list_slow(N, [N|Rest]) :-
    N > 0,
    N1 is N - 1,
    build_list_slow(N1, Rest1),
    append(Rest1, [N], Rest).  % O(n) each time!

build_list_fast(N, List) :-
    build_list_fast(N, List-[]).

build_list_fast(0, L-L).
build_list_fast(N, [N|Rest]-Tail) :-
    N > 0,
    N1 is N - 1,
    build_list_fast(N1, Rest-Tail).  % O(1) concatenation
```

## Strategy 6: Constraint Propagation

Use constraints instead of generate-and-test:

```prolog
% BAD: Generate and test
solve_bad(X, Y, Z) :-
    between(1, 1000, X),
    between(1, 1000, Y),
    between(1, 1000, Z),
    X + Y =:= Z,
    X * X + Y * Y =:= Z * Z.  % Pythagorean triple

% GOOD: Constraint propagation
:- use_module(library(clpfd)).

solve_good(X, Y, Z) :-
    [X, Y, Z] ins 1..1000,
    X + Y #= Z,
    X * X + Y * Y #= Z * Z,
    X #< Y,  % Remove symmetry
    label([X, Y, Z]).

% The bad version tries 1 billion combinations
% The good version uses constraint propagation to prune the search space
```

## Strategy 7: Data Structure Selection

Choose the right representation:

```prolog
% List - O(n) lookup
lookup_list(Key, [(Key, Value)|_], Value).
lookup_list(Key, [_|Rest], Value) :- lookup_list(Key, Rest, Value).

% Binary tree - O(log n) lookup
lookup_tree(Key, tree(Key, Value, _, _), Value).
lookup_tree(Key, tree(K, _, Left, _), Value) :-
    Key < K,
    lookup_tree(Key, Left, Value).
lookup_tree(Key, tree(K, _, _, Right), Value) :-
    Key > K,
    lookup_tree(Key, Right, Value).

% Hash table (using SWI-Prolog's dicts) - O(1) average
lookup_dict(Key, Dict, Value) :-
    Value = Dict.get(Key).
```

## Mercury: Performance by Design

Mercury's determinism declarations enable optimization:

```mercury
% The compiler knows this is det, can optimize aggressively
:- pred factorial(int::in, int::out) is det.
factorial(N, F) :-
    ( if N =< 0 then
        F = 1
    else
        factorial(N - 1, F1),
        F = N * F1
    ).

% The compiler knows this might fail, generates different code
:- pred lookup(list(pair(K, V))::in, K::in, V::out) is semidet.
lookup([Key - Value | _], Key, Value).
lookup([_ | Rest], Key, Value) :-
    lookup(Rest, Key, Value).

% Mercury can also do compile-time garbage collection
:- pred process_list(list(int)::di, list(int)::uo) is det.
% 'di' means destructive input - Mercury knows it can reuse memory
```

Mercury's performance tricks:

```mercury
% Uniqueness types for in-place updates
:- pred array_update(array(T)::array_di, int::in, T::in,
                     array(T)::array_uo) is det.

% Tail recursion modulo cons (TRMC)
:- pred map(pred(T, U)::in(pred(in, out) is det),
            list(T)::in, list(U)::out) is det.
map(_, [], []).
map(P, [X|Xs], [Y|Ys]) :-
    P(X, Y),
    map(P, Xs, Ys).  % Mercury optimizes this to a loop!
```

## miniKanren: Performance Considerations

miniKanren prioritizes purity over performance, but you can still optimize:

```clojure
; BAD: Infinite search space first
(run* [q]
  (fresh [x y]
    (membero x (range))  ; Infinite!
    (== x 5)
    (== q x)))

; GOOD: Constrain early
(run* [q]
  (fresh [x]
    (== x 5)
    (membero x (range 10))
    (== q x)))

; Use conda for committed choice (like cut)
(defn facto [n out]
  (conda
    [(== n 0) (== out 1)]
    [(fresh [n-1 r]
       (minuso n 1 n-1)
       (facto n-1 r)
       (multiplyo n r out))]))
```

## Profiling and Benchmarking

Always measure before optimizing:

```prolog
% SWI-Prolog profiling
?- profile(expensive_computation(X)).

% Shows:
%   Predicate              Box Entries Calls+Redos    Time
%   expensive_computation/1     1,000    10,000+5,000   45%
%   helper_pred/2              10,000    20,000+0       30%

% Time specific operations
?- time(my_predicate(Input, Output)).
% 1,234,567 inferences, 0.123 CPU in 0.124 seconds (99% CPU, 10037120 Lips)
```

## Common Performance Patterns

### Pattern 1: Early Failure
```prolog
% Check cheap conditions first
process(Data, Result) :-
    quick_check(Data),  % Fail fast
    expensive_validation(Data),
    complex_computation(Data, Result).
```

### Pattern 2: Partial Evaluation
```prolog
% Precompute what you can
:- initialization(precompute_tables).

precompute_tables :-
    findall(X-Y, expensive_computation(X, Y), Pairs),
    forall(member(X-Y, Pairs), assertz(cached(X, Y))).

fast_lookup(X, Y) :- cached(X, Y), !.
```

### Pattern 3: Chunking
```prolog
% Process large data in chunks
process_large_list([], []).
process_large_list(List, Result) :-
    length(Chunk, 1000),  % Process 1000 at a time
    append(Chunk, Rest, List), !,
    process_chunk(Chunk, ChunkResult),
    process_large_list(Rest, RestResult),
    append(ChunkResult, RestResult, Result).
process_large_list(List, Result) :-
    process_chunk(List, Result).  % Last chunk
```

## When Logic Programming Is Too Slow

Sometimes you need to drop to imperative code:

```prolog
% SWI-Prolog foreign predicate
:- foreign(fast_matrix_multiply(+term, +term, -term),
           c, matrix_multiply).

% In C:
foreign_t matrix_multiply(term_t a, term_t b, term_t result) {
    // Fast C implementation
    // ...
    return PL_unify(result, result_term);
}
```

Or use Mercury's FFI:

```mercury
:- pragma foreign_proc("C",
    fast_sort(In::in, Out::out),
    [will_not_call_mercury, promise_pure],
"
    // Quick sort in C
    Out = do_quicksort(In);
").
```

## Real-World Performance Case Study

Let's optimize a real problem: finding shortest paths in a large graph.

```prolog
% Version 1: Naive (unusable for large graphs)
shortest_path_v1(Start, End, Path) :-
    path(Start, End, Path),
    \+ (path(Start, End, OtherPath), shorter(OtherPath, Path)).

% Version 2: With cuts and better search order
shortest_path_v2(Start, End, Path) :-
    bfs([[Start]], End, RevPath),
    reverse(RevPath, Path).

bfs([[End|Path]|_], End, [End|Path]) :- !.
bfs([Path|Paths], End, Result) :-
    Path = [Node|_],
    findall([Next|Path],
            (edge(Node, Next), \+ member(Next, Path)),
            NewPaths),
    append(Paths, NewPaths, UpdatedPaths),
    bfs(UpdatedPaths, End, Result).

% Version 3: With tabling
:- table shortest_path_v3/3.
shortest_path_v3(Start, End, Path) :-
    shortest_path_v2(Start, End, Path).

% Version 4: With Dijkstra's algorithm
shortest_path_v4(Start, End, Path-Cost) :-
    dijkstra([(0-Start-[Start])], End, Path, Cost).

% Benchmarks on a 1000-node graph:
% v1: Gave up after 10 minutes
% v2: 5 seconds
% v3: 0.5 seconds (after first run)
% v4: 0.05 seconds
```

## Performance Checklist

Before declaring logic programming too slow:

- [ ] Are you using indexing?
- [ ] Can you add cuts to prevent useless backtracking?
- [ ] Would tabling help?
- [ ] Are your recursions tail-recursive?
- [ ] Are you using the right data structures?
- [ ] Can you constrain the search space?
- [ ] Have you profiled to find the actual bottleneck?
- [ ] Can you precompute anything?
- [ ] Would Mercury's types enable better optimization?

## The 80/20 Rule

In practice, 80% of your code can be elegant logic programming, and 20% can be optimized or even imperative. This hybrid approach gives you the best of both worlds:

```prolog
% Logic programming for the business logic
process_order(Order, Result) :-
    validate_order(Order),
    calculate_pricing(Order, Pricing),
    apply_discounts(Order, Pricing, FinalPricing),
    fast_json_encode(FinalPricing, Result).  % FFI to C for JSON encoding

% Where fast_json_encode/2 is a C function for performance
```

## What's Next?

You now know how to make logic programming fast enough for real-world use. In our final chapter, we'll reflect on the journey—from imperative thinking to relational reasoning—and look at where logic programming is heading.

Remember: Premature optimization is the root of all evil, even in logic programming. Write clear, correct code first. Make it fast only when you need to. And sometimes, "fast enough" is perfect.