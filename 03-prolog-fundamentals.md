# Chapter 3: Prolog: The Original Time Traveler

## Born in the 70s, Still Blowing Minds

Prolog emerged in 1972, around the same time as C, but while C was teaching computers to be obedient servants, Prolog was teaching them to think. Created by Alain Colmerauer and Philippe Roussel, it was meant for natural language processing, but it turned out to be good at... well, anything involving relationships and rules.

The name comes from "PROgrammation en LOGique" (French for "programming in logic"), which already tells you the French were thinking differently about computers. While everyone else was writing instructions, they were writing logical statements and letting the computer figure out the rest.

## The Anatomy of a Prolog Program

A Prolog program consists of exactly three things:
1. **Facts** - Things that are true
2. **Rules** - Ways to derive new truths
3. **Queries** - Questions about what's true

That's it. No main function, no entry point, no event loop. Just truths and questions about them.

### Facts: The Bedrock of Reality

Facts are unconditionally true statements about your world:

```prolog
% Facts about family relationships
parent(tom, sally).
parent(tom, bob).
parent(sally, john).
parent(sally, mary).
parent(bob, ann).

% Facts about properties
male(tom).
male(bob).
male(john).
female(sally).
female(mary).
female(ann).
```

Notice something? No types, no declarations, no boilerplate. Just statements. Prolog is refreshingly terse.

### Rules: The Logic Machine

Rules define relationships between facts:

```prolog
% A rule: "X is the father of Y if X is parent of Y and X is male"
father(X, Y) :- parent(X, Y), male(X).

% "X is the mother of Y if X is parent of Y and X is female"
mother(X, Y) :- parent(X, Y), female(X).

% "X is a grandparent of Z if X is parent of Y and Y is parent of Z"
grandparent(X, Z) :- parent(X, Y), parent(Y, Z).

% "X and Y are siblings if they share a parent"
sibling(X, Y) :- parent(P, X), parent(P, Y), X \= Y.
```

The `:-` is read as "if" and commas are logical ANDs. That's your entire syntax lesson for basic Prolog.

### Queries: Asking the Oracle

Now the fun part—asking questions:

```prolog
?- father(tom, sally).
true.

?- father(tom, Who).
Who = sally ;
Who = bob.

?- grandparent(Who, ann).
Who = tom.

?- sibling(john, mary).
true.
```

See that semicolon after `Who = sally`? That's you telling Prolog "give me another answer." It will backtrack and find all solutions. This is the time machine at work.

## Backtracking: The Art of Strategic Failure

Backtracking is Prolog's superpower and the thing that will hurt your imperative brain the most. When Prolog tries to prove something and fails, it doesn't give up—it travels back in time to the last choice point and tries a different path.

Let's watch it in action:

```prolog
% Some facts about courses and prerequisites
course(logic101).
course(ai201).
course(ml301).

prerequisite(logic101, ai201).
prerequisite(ai201, ml301).

% Can someone take a course?
can_take(Student, Course) :-
    completed(Student, Course).  % Already done it
can_take(Student, Course) :-
    \+ prerequisite(_, Course).   % No prerequisites
can_take(Student, Course) :-
    prerequisite(PreReq, Course),
    completed(Student, PreReq).

% Alice's completed courses
completed(alice, logic101).
completed(alice, ai201).

?- can_take(alice, ml301).
```

Prolog's thought process:
1. Try first rule: Has Alice completed ml301? No. **FAIL**
2. Backtrack. Try second rule: Does ml301 have prerequisites? Yes. **FAIL**
3. Backtrack. Try third rule: What's the prerequisite? ai201. Has Alice completed it? Yes! **SUCCESS**

You didn't program this search strategy. Prolog did it automatically.

## The Cut: When You Know You're Right

Sometimes you want to tell Prolog "Stop looking, you found it." That's what the cut (`!`) is for:

```prolog
% Without cut - finds all solutions
max_no_cut(X, Y, X) :- X >= Y.
max_no_cut(X, Y, Y) :- Y > X.

?- max_no_cut(3, 5, Max).
Max = 5 ;
false.  % Still looking for more solutions

% With cut - stops after first success
max_with_cut(X, Y, X) :- X >= Y, !.
max_with_cut(X, Y, Y).

?- max_with_cut(3, 5, Max).
Max = 5.  % No semicolon prompt - it knows it's done
```

The cut is like telling Prolog "Trust me, this is the only way." Use it wisely—it's powerful but can make programs harder to understand.

## Lists: Prolog's Favorite Data Structure

Lists in Prolog are beautiful in their simplicity:

```prolog
% List syntax
[]                      % Empty list
[1, 2, 3]              % List of three elements
[Head|Tail]            % List with first element Head and rest Tail
[1, 2|Rest]            % List starting with 1, 2, and continuing with Rest

% Classic list operations
member(X, [X|_]).
member(X, [_|Tail]) :- member(X, Tail).

append([], L, L).
append([H|T1], L2, [H|T3]) :- append(T1, L2, T3).

length([], 0).
length([_|Tail], N) :- length(Tail, N1), N is N1 + 1.
```

The beauty? These work in multiple directions:

```prolog
?- append([1,2], [3,4], Result).
Result = [1,2,3,4].

?- append([1,2], What, [1,2,3,4]).
What = [3,4].

?- append(What, [3,4], [1,2,3,4]).
What = [1,2].

?- append(A, B, [1,2,3]).
A = [], B = [1,2,3] ;
A = [1], B = [2,3] ;
A = [1,2], B = [3] ;
A = [1,2,3], B = [].
```

One predicate, four different use cases. Your imperative `concat()` function is crying.

## The Closed World Assumption

Prolog assumes that everything it doesn't know to be true is false. This is called the Closed World Assumption (CWA):

```prolog
likes(mary, food).
likes(mary, wine).
likes(john, wine).
likes(john, mary).

?- likes(mary, john).
false.  % Not because Mary dislikes John, but because we didn't say she likes him
```

This is different from SQL's three-valued logic (true/false/null) or the real world where unknown means unknown. In Prolog, unknown means false. It's a feature, not a bug.

## Arithmetic: The Imperative Refuge

When Prolog needs to do actual math (not just relationships), it temporarily becomes imperative with the `is` operator:

```prolog
?- X = 2 + 3.
X = 2+3.  % Just unifies X with the term "2+3", doesn't evaluate

?- X is 2 + 3.
X = 5.    % Actually computes

% Factorial
factorial(0, 1).
factorial(N, F) :-
    N > 0,
    N1 is N - 1,
    factorial(N1, F1),
    F is N * F1.
```

The `is` operator is Prolog admitting "Okay, fine, sometimes we need to actually calculate things."

## Debugging: Following the Time Traveler

Debugging Prolog is like being a detective with a time machine. You can watch the backtracking happen:

```prolog
?- trace.
true.

?- grandparent(tom, Who).
   Call: (8) grandparent(tom, _1234) ? creep
   Call: (9) parent(tom, _5678) ? creep
   Exit: (9) parent(tom, sally) ? creep
   Call: (9) parent(sally, _1234) ? creep
   Exit: (9) parent(sally, john) ? creep
   Exit: (8) grandparent(tom, john) ? creep
Who = john
```

You're literally watching Prolog's thought process. Each Call is a attempt, each Exit a success, each Fail a backtrack.

## Real Prolog in the Wild

Here's a Sudoku solver, because of course:

```prolog
:- use_module(library(clpfd)).

sudoku(Rows) :-
    length(Rows, 9),
    maplist(length_(9), Rows),
    append(Rows, Vs), Vs ins 1..9,
    maplist(all_distinct, Rows),
    transpose(Rows, Columns),
    maplist(all_distinct, Columns),
    Rows = [As,Bs,Cs,Ds,Es,Fs,Gs,Hs,Is],
    blocks(As, Bs, Cs),
    blocks(Ds, Es, Fs),
    blocks(Gs, Hs, Is).

blocks([], [], []).
blocks([N1,N2,N3|Ns1], [N4,N5,N6|Ns2], [N7,N8,N9|Ns3]) :-
    all_distinct([N1,N2,N3,N4,N5,N6,N7,N8,N9]),
    blocks(Ns1, Ns2, Ns3).

% Use it:
?- sudoku([
    [_,_,_,_,_,_,_,_,_],
    [_,_,_,_,_,3,_,8,5],
    [_,_,1,_,2,_,_,_,_],
    [_,_,_,5,_,7,_,_,_],
    [_,_,4,_,_,_,1,_,_],
    [_,9,_,_,_,_,_,_,_],
    [5,_,_,_,_,_,_,7,3],
    [_,_,2,_,1,_,_,_,_],
    [_,_,_,_,4,_,_,_,9]
], Solution).
```

That's it. That solves Sudoku. Not a solver for a specific puzzle—a solver for ALL Sudokus. You described the constraints, Prolog found the solution.

## The Philosophy of Prolog

Prolog isn't just a programming language; it's a different way of thinking about computation:

1. **Computation is search** - Every program execution is searching for solutions
2. **Failure is information** - Failed attempts teach the system what doesn't work
3. **Relations, not functions** - Everything is bidirectional
4. **Declarative, not imperative** - Say what, not how

## Your Prolog Toolbox

Modern Prolog (like SWI-Prolog) comes with batteries included:
- **DCG (Definite Clause Grammars)** - Parser combinators before they were cool
- **CLP(FD)** - Constraint solving over finite domains
- **Tabling** - Memoization for logic programs
- **Modules** - Because even logic needs organization
- **Foreign Function Interface** - When you need to talk to the imperative world

## When Prolog Shines

Prolog excels at:
- **Symbolic AI** - Natural language processing, expert systems
- **Constraint solving** - Scheduling, planning, optimization
- **Parsing** - Compilers, interpreters, DSLs
- **Theorem proving** - Formal verification, type checking
- **Graph problems** - Path finding, reachability, cycles

## The Prolog Gotchas

Let's be honest about the pain points:

1. **Termination** - It's easy to write infinite loops:
```prolog
% This never terminates for negative X
bad_factorial(X, F) :-
    bad_factorial(X1, F1),  % Recursive call before the test!
    X is X1 + 1,
    F is F1 * X.
```

2. **Numeric computation** - Prolog thinks symbolically, not numerically
3. **I/O and side effects** - Pure logic doesn't like the messy real world
4. **Performance** - Backtracking can be exponential
5. **Debugging complex programs** - The search tree can be huge

## Your First Real Prolog Program

Let's build something useful: a type checker for a simple language:

```prolog
% Type rules for a simple expression language
type(int(_), int).
type(bool(_), bool).
type(var(Name), Type) :- context(Name, Type).

type(add(E1, E2), int) :-
    type(E1, int),
    type(E2, int).

type(eq(E1, E2), bool) :-
    type(E1, T),
    type(E2, T).

type(if(Cond, Then, Else), T) :-
    type(Cond, bool),
    type(Then, T),
    type(Else, T).

% Example context
context(x, int).
context(y, int).
context(flag, bool).

% Query:
?- type(if(eq(var(x), var(y)), add(var(x), int(1)), int(0)), T).
T = int.
```

Congratulations! You just wrote a type checker in 15 lines that would take hundreds in an imperative language.

## The Prolog Mindset

To think in Prolog:
1. **Stop thinking about execution order** - Describe relationships
2. **Embrace non-determinism** - Multiple solutions are a feature
3. **Think in terms of search** - Your program is exploring possibilities
4. **Use unification creatively** - Pattern matching is everywhere
5. **Let Prolog do the work** - Don't micromanage the search

## What's Next?

Prolog set the stage, but it's not the only player. In the next chapter, we'll meet Mercury—what happens when you take Prolog's ideas and add static typing, mode declarations, and determinism analysis. It's like Prolog went to engineering school and got serious about reliability.

But before you move on, remember this: Prolog taught the world that programming doesn't have to be about telling the computer what to do. Sometimes, it's about telling the computer what's true and letting it figure out the rest.

And sometimes, just sometimes, that's exactly what you need.