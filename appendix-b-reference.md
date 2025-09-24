# Appendix B: Quick Reference Card

## Side-by-Side Syntax Comparison

### Basic Facts and Rules

| Concept | Prolog | Mercury | miniKanren (Scheme) |
|---------|---------|----------|---------------------|
| Fact | `parent(tom, bob).` | `parent(tom, bob).` | `(define parent '((tom bob)))` |
| Simple Rule | `mortal(X) :- human(X).` | `mortal(X) :- human(X).` | `(define (mortal x) (human x))` |
| Conjunction (AND) | `a(X), b(X)` | `a(X), b(X)` | `(fresh () (a x) (b x))` |
| Disjunction (OR) | `a(X); b(X)` | `a(X) ; b(X)` | `(conde [(a x)] [(b x)])` |
| Negation | `\+ a(X)` | `not a(X)` | N/A (use conda) |

### Variables and Unification

| Concept | Prolog | Mercury | miniKanren |
|---------|---------|----------|------------|
| Variable | `X`, `Var`, `_` | `X`, `Var`, `_` | `(lvar 'x)` or `x` |
| Anonymous var | `_` | `_` | `(lvar)` |
| Unification | `X = Y` | `X = Y` | `(== x y)` |
| Not unifiable | `X \= Y` | `X \= Y` | `(=/= x y)` |
| Arithmetic unify | `X is Y + 1` | `X = Y + 1` | Use arithmetic goals |

### Lists

| Operation | Prolog | Mercury | miniKanren |
|-----------|---------|----------|------------|
| Empty list | `[]` | `[]` | `'()` |
| List construction | `[1,2,3]` | `[1,2,3]` | `'(1 2 3)` |
| Head/Tail | `[H\|T]` | `[H\|T]` | `` `(,h . ,t)`` |
| Member check | `member(X, List)` | `member(X, List)` | `(membero x list)` |
| Append | `append(L1, L2, L3)` | `append(L1, L2, L3)` | `(appendo l1 l2 l3)` |
| Length | `length(List, N)` | `length(List, N)` | `(lengtho list n)` |

### Control Flow

| Concept | Prolog | Mercury | miniKanren |
|---------|---------|----------|------------|
| Cut | `!` | N/A (use if-then-else) | `conda` |
| If-then-else | `(C -> T ; E)` | `(if C then T else E)` | `conde` with conditions |
| Fail | `fail` | `fail` | `fail` |
| True/Success | `true` | `true` | `succeed` |
| Findall | `findall(X, goal(X), L)` | `solutions(pred, L)` | N/A |

### Queries/Running

| Operation | Prolog | Mercury | miniKanren |
|-----------|---------|----------|------------|
| Query | `?- goal(X).` | N/A (compiled) | `(run* (q) goal)` |
| Limited results | `?- goal(X).` (use `;`) | N/A | `(run n (q) goal)` |
| All solutions | `?- goal(X).` (`;` until done) | `solutions/2` | `(run* (q) goal)` |
| First solution | `?- goal(X), !.` | N/A | `(run 1 (q) goal)` |

## Common Predicates/Relations

### Prolog Built-ins

```prolog
% Type checking predicates
atom(X)          % X is an atom
number(X)        % X is a number
integer(X)       % X is an integer
float(X)         % X is a float
compound(X)      % X is a compound term
var(X)           % X is unbound variable
nonvar(X)        % X is bound

% List operations
append(L1, L2, L3)     % L3 is L1 + L2
member(X, List)        % X is member of List
select(X, List, Rest)  % Remove X from List giving Rest
nth0(N, List, Elem)    % 0-indexed element
nth1(N, List, Elem)    % 1-indexed element
reverse(List, Rev)     % Reverse a list
sort(List, Sorted)     % Sort and remove duplicates

% Arithmetic (use 'is')
X is Y + Z       % Addition
X is Y - Z       % Subtraction
X is Y * Z       % Multiplication
X is Y / Z       % Division
X is Y // Z      % Integer division
X is Y mod Z     % Modulo
X is Y ** Z      % Power

% Comparison
X =:= Y          % Arithmetic equality
X =\= Y          % Arithmetic inequality
X < Y            % Less than
X > Y            % Greater than
X =< Y           % Less or equal
X >= Y           % Greater or equal

% Meta-predicates
findall(X, Goal, List)   % Collect all solutions
bagof(X, Goal, List)     % Like findall but fails if no solutions
setof(X, Goal, List)     % Like bagof but sorted and unique
call(Goal)                % Call goal dynamically
```

### Mercury Built-ins

```mercury
% Type declarations
:- pred name(type1::mode1, type2::mode2) is determinism.
:- func name(type1, type2) = type3.

% Modes
in     % Input - must be ground
out    % Output - will be ground
di     % Destructive input
uo     % Unique output

% Determinisms
det      % Always succeeds exactly once
semidet  % Succeeds at most once
multi    % Succeeds at least once
nondet   % May fail or succeed multiple times
failure  % Always fails

% Common operations
list.append(L1, L2, L3)
list.member(X, List)
list.length(List, N)
list.reverse(List, Rev)
list.sort(List, Sorted)
string.append(S1, S2, S3)
int.to_string(Int, String)
```

### miniKanren Core

```scheme
; Core goals
(== x y)           ; Unify x and y
(=/= x y)          ; x and y not unifiable
(fresh (x y) goal) ; Introduce fresh variables
(conde [g1] [g2])  ; Disjunction (OR)
(fresh () g1 g2)   ; Conjunction (AND)

; Running queries
(run* (q) goal)    ; All solutions
(run n (q) goal)   ; First n solutions (n is a number)

; Common relations
(conso h t l)      ; l is [h|t]
(membero x l)      ; x is member of l
(appendo l1 l2 l3) ; l3 is l1 + l2
(lengtho l n)      ; length of l is n

; Arithmetic (Clojure core.logic)
(fd/+ x y z)       ; x + y = z
(fd/- x y z)       ; x - y = z
(fd/* x y z)       ; x * y = z
(fd/< x y)         ; x < y
```

## Debugging Commands

### Prolog Debugging

```prolog
trace.          % Enable trace mode
notrace.        % Disable trace mode
spy(pred/N).    % Set spy point on predicate
nospy(pred/N).  % Remove spy point
nodebug.        % Disable all debugging
gtrace.         % GUI tracer (SWI-Prolog)

% Trace interaction commands:
% c/creep - Step to next goal
% s/skip - Skip over goal
% l/leap - Continue to spy point
% a/abort - Abort execution
% f/fail - Force failure
```

### Mercury Debugging

```bash
# Compile with debugging
mmc --debug program.m

# Run with debugger
./program --debug

# Debugger commands:
# step - Execute one step
# next - Skip over calls
# continue - Continue execution
# break pred - Set breakpoint
# print var - Print variable value
```

### miniKanren Debugging

```scheme
; No standard debugger, use tracing
(define (trace-goal name goal)
  (lambda (s)
    (printf "~a: ~a\n" name s)
    (goal s)))

; Use in goals
(fresh (x)
  (trace-goal "before" (== x 5))
  (trace-goal "after" (== x 5)))
```

## Performance Tips Cheatsheet

### Prolog
- Use cuts to prevent backtracking
- Index on first argument
- Use tail recursion with accumulators
- Table recursive predicates
- Use difference lists for concatenation

### Mercury
- Declare proper determinism
- Use unique modes for destructive updates
- Enable optimization: `mmc -O3`
- Use tail recursion
- Profile with `mprof`

### miniKanren
- Order goals from most to least constraining
- Use conda for committed choice
- Avoid infinite domains early
- Consider constraint libraries

## Common Patterns

### Generate and Test
```prolog
% Prolog
solution(X) :-
    generate(X),  % Generate candidate
    test(X).      % Test if valid

% Mercury
solution(X) :-
    generate(X),
    test(X).

% miniKanren
(define (solution x)
  (fresh ()
    (generate x)
    (test x)))
```

### Accumulator Pattern
```prolog
% Prolog
sum(List, Sum) :- sum(List, 0, Sum).
sum([], Acc, Acc).
sum([H|T], Acc, Sum) :-
    NewAcc is Acc + H,
    sum(T, NewAcc, Sum).
```

### Difference Lists
```prolog
% Prolog
append_dl(A-B, B-C, A-C).

% Usage
?- append_dl([1,2|X]-X, [3,4|Y]-Y, Result-[]).
Result = [1,2,3,4].
```

## Error Messages Decoder

| Error | Meaning | Fix |
|-------|---------|-----|
| "Singleton variable" | Variable used only once | Use `_` or use variable twice |
| "Undefined predicate" | Predicate not defined | Define it or check spelling |
| "Type error" | Wrong type argument | Check argument types |
| "Instantiation error" | Variable not bound | Ensure variable is instantiated |
| "Out of stack" | Infinite recursion | Check base case, add cuts |
| "Mode error" (Mercury) | Wrong instantiation | Check mode declarations |

## Quick Conversion Guide

### From Imperative to Logic

| Imperative | Logic Programming |
|------------|-------------------|
| for loop | Recursion or findall |
| if-else | Multiple clauses or conditional |
| array[i] | nth0/nth1 predicate |
| x = x + 1 | NewX is X + 1 |
| return value | Unify with output parameter |
| null check | var/nonvar predicate |
| break | Cut (!) |
| continue | Fail and backtrack |
| while loop | Recursive predicate |
| hash table | Facts or tree structure |

## Essential Libraries

### Prolog (SWI-Prolog)
- `library(clpfd)` - Constraint logic programming
- `library(dcg/basics)` - DCG utilities
- `library(http/http_server)` - Web server
- `library(pengines)` - Web-based Prolog
- `library(tabling)` - Tabled execution

### Mercury
- `list` - List operations
- `map` - Dictionary/map structure
- `string` - String manipulation
- `io` - Input/output
- `solutions` - Collecting solutions

### miniKanren
- `core.logic.fd` - Finite domain constraints
- `core.logic.nominal` - Nominal logic
- `core.logic.pldb` - Persistent database

## Remember

- **Prolog**: Think "generate and test"
- **Mercury**: Think "types and modes"
- **miniKanren**: Think "pure relations"

When stuck, the communities are helpful and small enough that experts often answer directly.