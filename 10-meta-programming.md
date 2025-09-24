# Chapter 10: Meta-Programming and Other Dark Arts

## When Programs Write Programs

Welcome to the deep end. Meta-programming in logic programming is like Inception for code—programs reasoning about programs, rules generating rules, and predicates that rewrite themselves. If regular logic programming bent your mind, this chapter will tie it in a knot.

But with great power comes great "what the hell is this code doing?" So we'll also learn when to use these techniques and when to back away slowly.

## The Basics: Code as Data

In logic programming, code and data have the same representation. A Prolog term can be a fact, a rule, or just data:

```prolog
% This is data
tree(node(1, leaf, leaf)).

% This is code
parent(tom, bob).

% This is code that looks at code
is_fact(Term) :-
    clause(Term, true).

is_rule(Head) :-
    clause(Head, Body),
    Body \= true.

% Query the program itself
?- is_fact(parent(tom, bob)).
true.

?- is_rule(grandparent(_, _)).
true.
```

Your program can examine itself. This is the gateway drug to meta-programming.

## assert and retract: Dynamic Predicates

Prolog lets you modify the program at runtime:

```prolog
% Dynamic predicate declaration
:- dynamic learned_fact/2.

% Learning system that adds facts
learn(Fact) :-
    \+ learned_fact(Fact, _),  % Not already known
    get_time(Time),
    assertz(learned_fact(Fact, Time)),
    format("Learned: ~w at ~w~n", [Fact, Time]).

% Forgetting old facts
forget_old_facts(MaxAge) :-
    get_time(CurrentTime),
    forall(
        (learned_fact(Fact, Time), CurrentTime - Time > MaxAge),
        retract(learned_fact(Fact, Time))
    ).

% Self-modifying rules
add_rule(Head, Body) :-
    assertz((Head :- Body)).

% Example: Creating rules on the fly
?- add_rule(can_fly(X), (bird(X), \+ penguin(X))).
true.

?- can_fly(tweety).  % Will work if bird(tweety) is true
```

This is powerful but dangerous. You're modifying global state. In production, this is how you create unreproducible bugs.

## Term Manipulation: Surgery on Code

Logic programming represents everything as terms, and you can manipulate them:

```prolog
% Analyzing term structure
analyze_term(Term) :-
    Term =.. [Functor | Args],
    length(Args, Arity),
    format("Functor: ~w, Arity: ~w~n", [Functor, Arity]).

% Transforming predicates
transform_predicate(Input, Output) :-
    Input =.. [Functor | Args],
    atom_concat('transformed_', Functor, NewFunctor),
    Output =.. [NewFunctor | Args].

?- transform_predicate(parent(tom, bob), Result).
Result = transformed_parent(tom, bob).

% Building terms dynamically
build_term(Functor, Args, Term) :-
    Term =.. [Functor | Args].

?- build_term(foo, [1, 2, 3], Term).
Term = foo(1, 2, 3).
```

The `=..` operator (called "univ") converts between terms and lists. It's the Swiss Army knife of meta-programming.

## Higher-Order Predicates: Predicates about Predicates

```prolog
% call/1 - Execute a goal dynamically
execute_goal(Goal) :-
    call(Goal).

% call/N - Execute with additional arguments
map(_, [], []).
map(Pred, [H|T], [H2|T2]) :-
    call(Pred, H, H2),
    map(Pred, T, T2).

% Example predicate
double(X, Y) :- Y is X * 2.

?- map(double, [1,2,3], Result).
Result = [2,4,6].

% Filter implementation
filter(_, [], []).
filter(Pred, [H|T], Result) :-
    ( call(Pred, H) ->
        Result = [H|Rest]
    ;
        Result = Rest
    ),
    filter(Pred, T, Rest).

% Fold/Reduce
fold(_, Acc, [], Acc).
fold(Pred, Acc, [H|T], Result) :-
    call(Pred, Acc, H, NewAcc),
    fold(Pred, NewAcc, T, Result).
```

## The Meta-Interpreter: Prolog in Prolog

Here's where it gets weird. We can write a Prolog interpreter in Prolog:

```prolog
% Basic meta-interpreter
solve(true) :- !.
solve((A, B)) :- !,
    solve(A),
    solve(B).
solve((A ; B)) :- !,
    (solve(A) ; solve(B)).
solve(Goal) :-
    clause(Goal, Body),
    solve(Body).

% Using it
?- solve(parent(tom, X)).
X = sally ;
X = bob.
```

Why would you do this? To add features Prolog doesn't have:

```prolog
% Meta-interpreter with proof tree
solve_with_proof(true, true) :- !.
solve_with_proof((A, B), (ProofA, ProofB)) :- !,
    solve_with_proof(A, ProofA),
    solve_with_proof(B, ProofB).
solve_with_proof(Goal, proof(Goal, Proof)) :-
    clause(Goal, Body),
    solve_with_proof(Body, Proof).

% Meta-interpreter with depth limit
solve_depth(_, 0, _) :- !, fail.
solve_depth(true, _, true) :- !.
solve_depth((A, B), Depth, (ProofA, ProofB)) :- !,
    solve_depth(A, Depth, ProofA),
    solve_depth(B, Depth, ProofB).
solve_depth(Goal, Depth, Goal) :-
    Depth > 0,
    Depth1 is Depth - 1,
    clause(Goal, Body),
    solve_depth(Body, Depth1, _).

% Meta-interpreter with tracing
solve_trace(Goal, Indent) :-
    tab(Indent), write('Call: '), writeln(Goal),
    ( clause(Goal, Body) ->
        NewIndent is Indent + 2,
        solve_trace_body(Body, NewIndent),
        tab(Indent), write('Exit: '), writeln(Goal)
    ;
        tab(Indent), write('Fail: '), writeln(Goal),
        fail
    ).
```

## Generating Programs: The Ultimate Meta

Let's generate entire programs from specifications:

```prolog
% Generate a sorting algorithm from examples
generate_sort_predicate(Examples, Predicate) :-
    % Analyze examples to determine pattern
    findall((Input, Output),
        member(example(Input, Output), Examples),
        Patterns),

    % Generate base cases
    generate_base_cases(Patterns, BaseCases),

    % Generate recursive cases
    generate_recursive_cases(Patterns, RecursiveCases),

    % Combine into predicate
    append(BaseCases, RecursiveCases, Clauses),
    define_predicate(sort_generated, Clauses).

% Generate a parser from grammar specification
generate_parser(Grammar, Parser) :-
    findall(
        (Head --> Body),
        expand_grammar_rule(Grammar, Head, Body),
        Rules
    ),
    assert_dcg_rules(Rules).

% Example: Generate arithmetic evaluator
generate_evaluator :-
    % Define operator precedences
    OpPrec = [
        op(1, yfx, '+'),
        op(1, yfx, '-'),
        op(2, yfx, '*'),
        op(2, yfx, '/')
    ],

    % Generate parser rules
    forall(
        member(op(Prec, Assoc, Op), OpPrec),
        generate_operator_rule(Prec, Assoc, Op)
    ),

    % Generate evaluation rules
    forall(
        member(op(_, _, Op), OpPrec),
        generate_eval_rule(Op)
    ).
```

## miniKanren: Meta-Programming Paradise

miniKanren takes meta-programming to the extreme. Everything is relations, including the interpreter:

```scheme
; The eval relation - relates expressions to their values
(define (evalo exp val)
  (conde
    ; Literals evaluate to themselves
    [(numbero exp) (== exp val)]

    ; Variables lookup in environment
    [(symbolo exp) (lookupo exp env val)]

    ; Lambda expressions
    [(fresh (x body)
       (== `(lambda (,x) ,body) exp)
       (== `(closure ,x ,body ,env) val))]

    ; Application
    [(fresh (rator rand arg env^ x body)
       (== `(,rator ,rand) exp)
       (evalo rator `(closure ,x ,body ,env^))
       (evalo rand arg)
       (evalo body val `((,x . ,arg) . ,env^)))]))

; Quine generation - find a program that evaluates to itself
(run 1 (q) (evalo q q))
; Finds a quine!
```

## Mercury: Meta-Programming with Types

Mercury's meta-programming is more controlled due to its type system:

```mercury
:- type term
    --->    functor(string, list(term))
    ;       var(string)
    ;       integer(int)
    ;       atom(string).

:- pred interpret(term::in, term::out) is semidet.

interpret(integer(N), integer(N)).
interpret(atom(A), atom(A)).

interpret(functor("plus", [A, B]), integer(Result)) :-
    interpret(A, integer(NA)),
    interpret(B, integer(NB)),
    Result = NA + NB.

% Type-safe term construction
:- func construct_term(string, list(term)) = term.
construct_term(Name, Args) = functor(Name, Args).

% Reflection with types
:- pred type_of(term::in, type_desc::out) is det.
type_of(integer(_), type_desc("integer")).
type_of(atom(_), type_desc("atom")).
type_of(functor(_, _), type_desc("compound")).
```

Mercury's approach is safer but less flexible. You can't modify the program at runtime, but you can still reason about terms and generate code.

## Practical Meta-Programming: A Query Optimizer

Let's build something useful: a query optimizer that rewrites queries for better performance:

```prolog
% Query optimizer using meta-programming
optimize_query(Query, Optimized) :-
    analyze_query(Query, Analysis),
    apply_optimizations(Query, Analysis, Optimized).

% Analyze query structure
analyze_query(Query, analysis(Vars, Constraints, Joins)) :-
    term_variables(Query, Vars),
    extract_constraints(Query, Constraints),
    extract_joins(Query, Joins).

% Optimization rules
optimize_rule(
    (member(X, LongList), cheap_test(X)),
    (cheap_test(X), member(X, LongList))
) :- !.  % Filter early

optimize_rule(
    (expensive_op(X), expensive_op(X)),
    (expensive_op(X))
) :- !.  % Eliminate duplicates

optimize_rule(
    findall(X, (goal1(X), goal2(X)), L),
    findall(X, optimized_goal(X), L)
) :-
    can_merge(goal1, goal2, optimized_goal), !.

% Apply optimizations recursively
apply_optimizations(Query, _, Query) :-
    \+ optimize_rule(Query, _), !.

apply_optimizations(Query, Analysis, Optimized) :-
    optimize_rule(Query, Intermediate),
    apply_optimizations(Intermediate, Analysis, Optimized).

% Cost-based optimization
estimate_cost(member(_, List), Cost) :-
    length(List, N),
    Cost is N.

estimate_cost((A, B), Cost) :-
    estimate_cost(A, CostA),
    estimate_cost(B, CostB),
    Cost is CostA + CostB.

reorder_by_cost(Goals, Reordered) :-
    findall(cost(Cost, Goal),
        (member(Goal, Goals), estimate_cost(Goal, Cost)),
        Costed),
    sort(Costed, Sorted),
    findall(Goal, member(cost(_, Goal), Sorted), Reordered).
```

## Macro Systems: Compile-Time Meta-Programming

Some Prolog systems support term expansion (macros):

```prolog
% Define a macro system
:- multifile term_expansion/2.

% Macro: Generate getters and setters
term_expansion(
    record(Name, Fields),
    Clauses
) :-
    generate_constructor(Name, Fields, Constructor),
    generate_getters(Name, Fields, Getters),
    generate_setters(Name, Fields, Setters),
    append([Constructor | Getters], Setters, Clauses).

generate_constructor(Name, Fields, Clause) :-
    length(Fields, Arity),
    functor(Term, Name, Arity),
    Term =.. [Name | Vars],
    pairs_keys_values(Fields, Names, Vars),
    Clause = (create(Name, Fields, Term) :- true).

% Use the macro
record(person, [name, age, email]).

% This expands to:
% create(person, [Name, Age, Email], person(Name, Age, Email)).
% get_name(person(Name, _, _), Name).
% set_name(person(_, Age, Email), Name, person(Name, Age, Email)).
% ... etc
```

## The Dark Art: Self-Modifying Code

Here's where we enter dangerous territory:

```prolog
% Self-optimizing predicate
:- dynamic cached_result/2.
:- dynamic computation_count/2.

smart_compute(Input, Result) :-
    ( cached_result(Input, Result) ->
        true  % Use cache
    ;
        compute_expensive(Input, Result),
        maybe_cache(Input, Result)
    ).

maybe_cache(Input, Result) :-
    update_count(Input),
    computation_count(Input, Count),
    ( Count > 3 ->  % Cache after 3 computations
        assertz(cached_result(Input, Result))
    ;
        true
    ).

% Self-modifying optimization
optimize_self :-
    findall(
        pattern(Pattern, Replacement, Count),
        (
            call_pattern_stats(Pattern, Count),
            Count > 100,
            optimize_pattern(Pattern, Replacement)
        ),
        Optimizations
    ),
    apply_optimizations_to_self(Optimizations).

apply_optimizations_to_self([]).
apply_optimizations_to_self([pattern(Old, New, _) | Rest]) :-
    forall(
        clause(Head, Body),
        maybe_replace_clause(Head, Body, Old, New)
    ),
    apply_optimizations_to_self(Rest).
```

## Reflection and Introspection

Examining the program's structure at runtime:

```prolog
% List all predicates
all_predicates(Predicates) :-
    findall(
        Functor/Arity,
        current_predicate(Functor/Arity),
        Predicates
    ).

% Analyze predicate dependencies
predicate_dependencies(Pred/Arity, Dependencies) :-
    functor(Head, Pred, Arity),
    findall(
        Dep,
        (
            clause(Head, Body),
            extract_called_predicates(Body, Called),
            member(Dep, Called)
        ),
        DepsWithDuplicates
    ),
    sort(DepsWithDuplicates, Dependencies).

% Generate call graph
generate_call_graph(Graph) :-
    all_predicates(Predicates),
    findall(
        edge(Pred, Dep),
        (
            member(Pred, Predicates),
            predicate_dependencies(Pred, Deps),
            member(Dep, Deps)
        ),
        Graph
    ).

% Find unused predicates
find_unused_predicates(Unused) :-
    all_predicates(All),
    findall(P,
        (
            member(P, All),
            \+ (
                predicate_dependencies(_, Deps),
                member(P, Deps)
            )
        ),
        Unused
    ).
```

## The Dangers and Pitfalls

### 1. Debugging Nightmare

Meta-programmed code is hard to debug:

```prolog
% This looks innocent
?- solve_with_transformation(Goal, Result).

% But it might:
% 1. Rewrite Goal into OptimizedGoal
% 2. Add temporary clauses
% 3. Execute with modified semantics
% 4. Clean up temporary changes
% 5. Transform the result

% Good luck setting a breakpoint in that!
```

### 2. Performance Uncertainty

```prolog
% Meta-programming can kill performance
slow_meta(Goal) :-
    term_to_atom(Goal, Atom),
    atom_to_term(Atom, NewGoal),
    call(NewGoal).  % Lots of overhead!

% Direct call is always faster
fast_direct(Goal) :-
    call(Goal).
```

### 3. Type Safety Goes Out the Window

Even in Mercury, meta-programming weakens type safety:

```mercury
% Once you're manipulating terms, types can't help you
:- pred eval_term(term::in, value::out) is semidet.
% What if term doesn't represent a valid expression?
% Runtime error!
```

## When to Use Meta-Programming

### DO Use It For:

1. **DSL Implementation**: Creating domain-specific languages
2. **Code Generation**: Generating boilerplate code
3. **Query Optimization**: Rewriting for performance
4. **Debugging Tools**: Tracers, profilers, analyzers
5. **Proof Systems**: Theorem provers, verification

### DON'T Use It For:

1. **Regular Business Logic**: Keep it simple
2. **Performance-Critical Code**: Meta-programming adds overhead
3. **Team Projects**: Unless everyone understands it
4. **Safety-Critical Systems**: Too many ways to fail

## A Complete Example: Rule Engine Generator

Let's build a system that generates rule engines from specifications:

```prolog
% Rule engine generator
generate_rule_engine(Specification, EngineName) :-
    parse_specification(Specification, Rules),
    optimize_rules(Rules, OptimizedRules),
    generate_engine_code(OptimizedRules, Code),
    assert_engine(EngineName, Code).

parse_specification(Spec, Rules) :-
    findall(
        rule(Priority, Conditions, Actions),
        parse_rule(Spec, Priority, Conditions, Actions),
        UnsortedRules
    ),
    sort(UnsortedRules, Rules).  % Sort by priority

optimize_rules(Rules, Optimized) :-
    merge_similar_rules(Rules, Merged),
    eliminate_redundant_conditions(Merged, Cleaned),
    reorder_conditions(Cleaned, Optimized).

generate_engine_code(Rules, Code) :-
    generate_main_predicate(Rules, MainPred),
    generate_helper_predicates(Rules, Helpers),
    append([MainPred], Helpers, Code).

% Usage
?- generate_rule_engine("
    rule high_value_customer:
        when: purchase_total > 1000 and customer_age > 2
        then: apply_discount(0.2)

    rule loyal_customer:
        when: purchase_count > 10
        then: apply_discount(0.1)
", my_engine).

?- my_engine(CustomerData, Actions).
```

## The Ultimate Meta: Evolving Programs

```prolog
% Genetic programming in Prolog
evolve_program(FitnessGoal, Program) :-
    initial_population(Population),
    evolve_generation(Population, FitnessGoal, 0, Program).

evolve_generation(Population, Goal, Generation, Winner) :-
    evaluate_population(Population, Goal, Fitness),
    best_fitness(Fitness, BestFit),
    ( BestFit >= Goal ->
        best_program(Population, Fitness, Winner)
    ;
        select_parents(Population, Fitness, Parents),
        crossover(Parents, Children),
        mutate(Children, Mutated),
        NextGen is Generation + 1,
        evolve_generation(Mutated, Goal, NextGen, Winner)
    ).

mutate(Program, Mutated) :-
    random(0.0, 1.0, R),
    ( R < 0.1 ->  % 10% mutation rate
        random_modification(Program, Mutated)
    ;
        Mutated = Program
    ).
```

## What's Next?

Meta-programming gives you god-like power over your code, but remember: with great power comes great incomprehensibility. Use these techniques sparingly, document heavily, and always ask yourself: "Will I understand this in six months?"

In Chapter 11, we'll come back down to earth and talk about performance—how to make your logic programs fast enough for production, and when to admit defeat and drop down to imperative code.

You've seen behind the curtain. You know programs can write programs. Use this knowledge wisely, or at least entertainingly.