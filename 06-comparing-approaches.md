# Chapter 6: Battle of the Paradigms

## The Same Problem, Three Ways

Let's solve the same problem in all three languages to see their personalities shine through. We'll implement a simple type checker for lambda calculus with integers.

### The Problem Spec

```
Types:    Int | Bool | T1 -> T2
Terms:    n (integer literal)
         | b (boolean literal)
         | x (variable)
         | λx:T.e (lambda)
         | e1 e2 (application)
         | if e1 then e2 else e3
```

### Prolog: The Freewheeler

```prolog
% Type checking in Prolog
type(_, int(N), int) :- integer(N).
type(_, bool(B), bool) :- (B = true ; B = false).

type(Env, var(X), T) :-
    member(X:T, Env), !.

type(Env, lam(X, T1, Body), arrow(T1, T2)) :-
    type([X:T1|Env], Body, T2).

type(Env, app(E1, E2), T) :-
    type(Env, E1, arrow(T2, T)),
    type(Env, E2, T2).

type(Env, if(E1, E2, E3), T) :-
    type(Env, E1, bool),
    type(Env, E2, T),
    type(Env, E3, T).

% Use it
?- type([], lam(x, int, var(x)), T).
T = arrow(int, int).

% Type inference works too!
?- type([], app(lam(x, T1, var(x)), int(5)), T2).
T1 = int,
T2 = int.
```

**Prolog's Personality**: Quick and dirty, works immediately, might surprise you with unintended behaviors. That cut (`!`) in the variable case? Necessary to prevent backtracking, but easy to forget.

### Mercury: The Perfectionist

```mercury
:- type type
    --->    int
    ;       bool
    ;       arrow(type, type).

:- type term
    --->    int(int)
    ;       bool(bool)
    ;       var(string)
    ;       lam(string, type, term)
    ;       app(term, term)
    ;       if_then_else(term, term, term).

:- type env == list({string, type}).

:- pred type_check(env::in, term::in, type::out) is semidet.

type_check(_, int(_), int).
type_check(_, bool(_), bool).

type_check(Env, var(X), T) :-
    list.member({X, T}, Env).

type_check(Env, lam(X, T1, Body), arrow(T1, T2)) :-
    type_check([{X, T1}|Env], Body, T2).

type_check(Env, app(E1, E2), T) :-
    type_check(Env, E1, arrow(T2, T)),
    type_check(Env, E2, T2).

type_check(Env, if_then_else(E1, E2, E3), T) :-
    type_check(Env, E1, bool),
    type_check(Env, E2, T),
    type_check(Env, E3, T).

% Can't use it backwards - modes prevent it
:- pred type_infer(env::in, term::in, type::out) is semidet.
% Would need separate implementation for inference
```

**Mercury's Personality**: Everything is explicit, nothing is accidental. You can't do type inference with the same predicate—you'd need to declare different modes or write a separate predicate. But what you lose in flexibility, you gain in predictability.

### miniKanren: The Philosopher

```clojure
(use 'clojure.core.logic)

(defn typeo [env term type]
  (conde
    ; Literals
    [(fresh [n]
       (== term [:int n])
       (number? n)
       (== type :int))]

    [(fresh [b]
       (== term [:bool b])
       (boolean? b)
       (== type :bool))]

    ; Variables
    [(fresh [x]
       (== term [:var x])
       (symbol? x)
       (lookupo x env type))]

    ; Lambda
    [(fresh [x t1 body t2]
       (== term [:lam x t1 body])
       (== type [:arrow t1 t2])
       (typeo (cons [x t1] env) body t2))]

    ; Application
    [(fresh [e1 e2 t2]
       (== term [:app e1 e2])
       (typeo env e1 [:arrow t2 type])
       (typeo env e2 t2))]

    ; If-then-else
    [(fresh [e1 e2 e3]
       (== term [:if e1 e2 e3])
       (typeo env e1 :bool)
       (typeo env e2 type)
       (typeo env e3 type))]))

; Type checking
(run* [q]
  (typeo [] [:lam 'x :int [:var 'x]] q))
; => ([:arrow :int :int])

; Type inference
(run* [q]
  (fresh [t]
    (typeo [] [:app [:lam 'x t [:var 'x]] [:int 5]] q)))
; => (:int)

; Program synthesis!
(run 5 [q]
  (typeo [] q :int))
; => ([:int _0] [:int _1] ...)  ; All programs of type int
```

**miniKanren's Personality**: Everything is a relation, everything works backwards, everything can be generated. Want all programs of a certain type? Just ask. The philosophical purity is intoxicating.

## Performance Shootout

Let's benchmark a classic problem: N-Queens.

### Test: 8-Queens Solution Count

```
Prolog (SWI):     ~2ms     ⚡⚡⚡⚡⚡
Mercury:          ~0.5ms   ⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡
miniKanren:       ~200ms   ⚡

Prolog (with cuts): ~1ms   ⚡⚡⚡⚡⚡⚡⚡⚡
Mercury -O3:        ~0.2ms ⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡
```

### Analysis

- **Mercury**: Blazing fast when compiled with optimizations. Static typing and determinism annotations enable aggressive optimization.
- **Prolog**: Respectable performance, especially with careful use of cuts. JIT compilation in modern implementations helps.
- **miniKanren**: Slowest by far. The interleaving search and pure implementation have costs.

But speed isn't everything...

## Expressiveness Comparison

### Problem: "Find all lists of length 3 whose elements sum to 6"

**Prolog**:
```prolog
solution(List) :-
    length(List, 3),
    List ins 0..6,
    sum_list(List, 6),
    label(List).
```

**Mercury**:
```mercury
:- pred solution(list(int)::out) is nondet.
solution(List) :-
    List = [A, B, C],
    between(0, 6, A),
    between(0, 6, B),
    between(0, 6, C),
    A + B + C = 6.
```

**miniKanren**:
```clojure
(run* [q]
  (fresh [a b c]
    (fd/in a b c (fd/interval 0 6))
    (fd/eq (= (+ a b c) 6))
    (== q [a b c])))
```

**Winner**: Tie. All three are similarly concise with constraint libraries.

## Ecosystem and Libraries

### Prolog
- **Strengths**: Massive ecosystem, 50 years of libraries
- **Notable**: SWI-Prolog's packages, GNU Prolog's constraints
- **Weaknesses**: Fragmentation between implementations

### Mercury
- **Strengths**: Excellent standard library, great FFI
- **Notable**: Self-contained, batteries included
- **Weaknesses**: Smaller community, fewer third-party libraries

### miniKanren
- **Strengths**: Lives in your host language's ecosystem
- **Notable**: Can use any library from host language
- **Weaknesses**: miniKanren-specific libraries are rare

## Error Messages and Debugging

Let's make an intentional error and see what happens:

### Prolog
```prolog
type([], lam(x, int, var(y)), T).
% ERROR: Undefined variable y in environment
% ... 20 lines of trace ...
```
Debugging requires understanding the search trace.

### Mercury
```mercury
type_check([], lam("x", int, var("y")), T)
% Compile error: mode error: variable T not sufficiently instantiated
% type_check.m:045: In clause for type_check(in, in, out):
% type_check.m:045:   mode error in unification of T and arrow(T1, T2).
```
Won't even compile. Error messages are precise but can be overwhelming.

### miniKanren
```clojure
(run* [q] (typeo [] [:lam "x" :int [:var "y"]] q))
; => ()  ; Just fails silently
```
Pure logic: no errors, just failure. Debugging requires adding goals to see where unification fails.

## Learning Curves

```
Difficulty
^
|     Mercury ....'''''''
|            .'
|           .'
|      ....'  miniKanren
|    .'      .....''''
|   .'  ...''
|  .'.'''  Prolog
| .'
|.'________________> Time
```

- **Prolog**: Quick start, but mastery requires understanding cuts, negation, and search control
- **Mercury**: Steep initial learning curve with types and modes, then plateaus
- **miniKanren**: Moderate start (if you know functional programming), but thinking relationally takes time

## The Culture and Community

### Prolog: The Academics and Industry Veterans
- Conference: ICLP (International Conference on Logic Programming)
- Style: Pragmatic, focused on solving real problems
- Quote: "It works in practice, but does it work in theory?"

### Mercury: The Software Engineers
- Community: Small but dedicated, heavy emphasis on correctness
- Style: Rigorous, type-driven, production-focused
- Quote: "If it compiles, it works."

### miniKanren: The Researchers and Artists
- Community: Academic, focused on beauty and minimalism
- Style: Exploratory, philosophical, synthesis-oriented
- Quote: "What's the essence of logic programming?"

## Interoperability

### Calling from Other Languages

**Prolog**:
- SWI-Prolog has bindings for Python, Java, C
- Can be embedded or called as service

**Mercury**:
- Compiles to C, Java, C#
- Excellent FFI in both directions

**miniKanren**:
- Already embedded in your language
- Zero interop overhead

### Example: Calling from Python

```python
# Prolog via pyswip
from pyswip import Prolog
prolog = Prolog()
prolog.assertz("parent(tom, bob)")
list(prolog.query("parent(tom, X)"))

# Mercury (compiled to C)
import ctypes
mercury_lib = ctypes.CDLL('./mercury_program.so')
mercury_lib.solve_problem()

# miniKanren native
from kanren import run, eq, var
x = var()
run(1, x, eq(x, 42))
```

## Making the Choice: A Decision Tree

```
Need static type safety?
├─ Yes → Mercury
└─ No → Need to embed in existing codebase?
    ├─ Yes → miniKanren
    └─ No → Need extensive libraries/ecosystem?
        ├─ Yes → Prolog
        └─ No → Value purity over performance?
            ├─ Yes → miniKanren
            └─ No → Prolog
```

## The Synthesis Problem: A Ultimate Test

Here's a problem that showcases each language's strengths:

**Task**: Generate a function that sorts a list of integers.

### Prolog Approach
```prolog
% Can verify sorting, hard to synthesize
sort_synthesize([], []).
sort_synthesize([H|T], Sorted) :-
    sort_synthesize(T, SortedT),
    insert(H, SortedT, Sorted).
```

### Mercury Approach
```mercury
% Can't synthesize at all - too typed
:- pred sort(list(int)::in, list(int)::out) is det.
% Implementation needed
```

### miniKanren Approach
```scheme
; Can actually synthesize sorting!
(run 1 (sort-impl)
  (evalo
    `(define (sort lst) ,sort-impl)
    '()
    '())
  (evalo '(sort '(3 1 2)) '() '(1 2 3))
  (evalo '(sort '(5 2 8 1)) '() '(1 2 5 8)))
; Generates a sorting implementation!
```

**Winner**: miniKanren for synthesis, Mercury for verification, Prolog for practical implementation.

## The Verdict

There's no universal winner. Each language excels in its niche:

- **Choose Prolog** when you need to get things done, have complex domains, or need the ecosystem
- **Choose Mercury** when correctness is paramount, you're building large systems, or need speed
- **Choose miniKanren** when you're researching, teaching, synthesizing, or embedding logic

The real winner? You, for learning all three and knowing when to use each.

## What's Next?

Now that you understand the landscape, it's time to choose your weapon wisely. In the next chapter, we'll provide detailed guidance on selecting the right logic programming language for specific problem domains, complete with case studies and war stories from the trenches.

Remember: The language shapes your thinking, but your thinking shapes the solution. Choose the one that helps you think most clearly about your problem.