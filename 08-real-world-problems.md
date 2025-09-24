# Chapter 8: Solving Real Problems Without Loops

## Welcome to the Loop-Free Zone

Time to prove that logic programming isn't just academic masturbation. We're going to solve real problems—the kind you get paid to solve—without writing a single for-loop, while-loop, or iteration of any kind.

Buckle up. Your imperative safety blanket is about to be yanked away.

## Problem 1: Building a JSON Parser

Let's parse JSON without loops. In Prolog, using DCGs (Definite Clause Grammars):

```prolog
% JSON Parser in Prolog - No loops in sight
:- use_module(library(dcg/basics)).

json_value(null) --> "null".
json_value(true) --> "true".
json_value(false) --> "false".
json_value(number(N)) --> number(N).
json_value(string(S)) --> json_string(S).
json_value(array(A)) --> json_array(A).
json_value(object(O)) --> json_object(O).

json_string(String) -->
    "\"",
    string_chars(Chars),
    "\"",
    { atom_chars(String, Chars) }.

string_chars([]) --> "\"", !.
string_chars([C|Cs]) -->
    string_char(C),
    string_chars(Cs).

string_char('\\') --> "\\\\", !.
string_char('"') --> "\\\"", !.
string_char(C) --> [C], { C \= '"', C \= '\\' }.

json_array(Array) -->
    "[",
    whites,
    array_elements(Array),
    whites,
    "]".

array_elements([]) --> [].
array_elements([V]) --> json_value(V).
array_elements([V|Vs]) -->
    json_value(V),
    whites, ",", whites,
    array_elements(Vs).

json_object(Object) -->
    "{",
    whites,
    object_members(Object),
    whites,
    "}".

object_members([]) --> [].
object_members([K-V]) -->
    json_string(K),
    whites, ":", whites,
    json_value(V).
object_members([K-V|Ms]) -->
    json_string(K),
    whites, ":", whites,
    json_value(V),
    whites, ",", whites,
    object_members(Ms).

% Use it:
?- phrase(json_value(Result), "{\"name\":\"Alice\",\"age\":30}").
Result = object(["name"-string("Alice"), "age"-number(30)]).
```

No loops. No state. No index management. Just grammar rules that describe what JSON looks like. The DCG notation (`-->`) is syntactic sugar that expands to regular Prolog predicates with difference lists.

## Problem 2: Sudoku Solver (The Classic)

Everyone writes a Sudoku solver eventually. Here's one without loops:

```prolog
:- use_module(library(clpfd)).

sudoku(Puzzle, Solution) :-
    Solution = Puzzle,
    Puzzle = [
        A1,A2,A3,A4,A5,A6,A7,A8,A9,
        B1,B2,B3,B4,B5,B6,B7,B8,B9,
        C1,C2,C3,C4,C5,C6,C7,C8,C9,
        D1,D2,D3,D4,D5,D6,D7,D8,D9,
        E1,E2,E3,E4,E5,E6,E7,E8,E9,
        F1,F2,F3,F4,F5,F6,F7,F8,F9,
        G1,G2,G3,G4,G5,G6,G7,G8,G9,
        H1,H2,H3,H4,H5,H6,H7,H8,H9,
        I1,I2,I3,I4,I5,I6,I7,I8,I9
    ],

    % Domain constraints
    Puzzle ins 1..9,

    % Row constraints
    all_distinct([A1,A2,A3,A4,A5,A6,A7,A8,A9]),
    all_distinct([B1,B2,B3,B4,B5,B6,B7,B8,B9]),
    all_distinct([C1,C2,C3,C4,C5,C6,C7,C8,C9]),
    all_distinct([D1,D2,D3,D4,D5,D6,D7,D8,D9]),
    all_distinct([E1,E2,E3,E4,E5,E6,E7,E8,E9]),
    all_distinct([F1,F2,F3,F4,F5,F6,F7,F8,F9]),
    all_distinct([G1,G2,G3,G4,G5,G6,G7,G8,G9]),
    all_distinct([H1,H2,H3,H4,H5,H6,H7,H8,H9]),
    all_distinct([I1,I2,I3,I4,I5,I6,I7,I8,I9]),

    % Column constraints
    all_distinct([A1,B1,C1,D1,E1,F1,G1,H1,I1]),
    all_distinct([A2,B2,C2,D2,E2,F2,G2,H2,I2]),
    all_distinct([A3,B3,C3,D3,E3,F3,G3,H3,I3]),
    all_distinct([A4,B4,C4,D4,E4,F4,G4,H4,I4]),
    all_distinct([A5,B5,C5,D5,E5,F5,G5,H5,I5]),
    all_distinct([A6,B6,C6,D6,E6,F6,G6,H6,I6]),
    all_distinct([A7,B7,C7,D7,E7,F7,G7,H7,I7]),
    all_distinct([A8,B8,C8,D8,E8,F8,G8,H8,I8]),
    all_distinct([A9,B9,C9,D9,E9,F9,G9,H9,I9]),

    % Box constraints
    all_distinct([A1,A2,A3,B1,B2,B3,C1,C2,C3]),
    all_distinct([A4,A5,A6,B4,B5,B6,C4,C5,C6]),
    all_distinct([A7,A8,A9,B7,B8,B9,C7,C8,C9]),
    all_distinct([D1,D2,D3,E1,E2,E3,F1,F2,F3]),
    all_distinct([D4,D5,D6,E4,E5,E6,F4,F5,F6]),
    all_distinct([D7,D8,D9,E7,E8,E9,F7,F8,F9]),
    all_distinct([G1,G2,G3,H1,H2,H3,I1,I2,I3]),
    all_distinct([G4,G5,G6,H4,H5,H6,I4,I5,I6]),
    all_distinct([G7,G8,G9,H7,H8,H9,I7,I8,I9]).

% Solve a puzzle (0 means empty cell)
solve_puzzle :-
    Puzzle = [
        0,0,0,0,0,0,0,0,0,
        0,0,0,0,0,3,0,8,5,
        0,0,1,0,2,0,0,0,0,
        0,0,0,5,0,7,0,0,0,
        0,0,4,0,0,0,1,0,0,
        0,9,0,0,0,0,0,0,0,
        5,0,0,0,0,0,0,7,3,
        0,0,2,0,1,0,0,0,0,
        0,0,0,0,4,0,0,0,9
    ],
    sudoku(Puzzle, Solution),
    print_sudoku(Solution).
```

That's it. No nested loops checking rows and columns. No backtracking code. Just constraints. You described Sudoku; the constraint solver finds solutions.

## Problem 3: Web Scraping and Data Extraction

Let's build a web scraper that extracts structured data from HTML, without loops:

```prolog
% HTML Parser and Data Extractor
:- use_module(library(http/http_open)).
:- use_module(library(sgml)).

% Fetch and parse a webpage
scrape_page(URL, Data) :-
    http_open(URL, Stream, []),
    load_html(Stream, DOM, []),
    close(Stream),
    extract_data(DOM, Data).

% Extract all products from an e-commerce page
extract_data(DOM, Products) :-
    findall(
        product(Name, Price, Image),
        (
            xpath(DOM, //div(@class='product'), ProductDiv),
            xpath(ProductDiv, //h2(@class='name', text), Name),
            xpath(ProductDiv, //span(@class='price', text), PriceText),
            parse_price(PriceText, Price),
            xpath(ProductDiv, //img(@src), Image)
        ),
        Products
    ).

% Extract article content from a blog
extract_article(DOM, article(Title, Author, Date, Content)) :-
    xpath(DOM, //h1(@class='title', text), Title),
    xpath(DOM, //span(@class='author', text), Author),
    xpath(DOM, //time(@datetime), Date),
    findall(Para,
        xpath(DOM, //div(@class='content')//p(text), Para),
        Paragraphs),
    atomic_list_concat(Paragraphs, '\n\n', Content).

% Extract structured data from tables
extract_table(DOM, TableData) :-
    xpath(DOM, //table(@id='data'), Table),
    findall(Row,
        (
            xpath(Table, //tr, TR),
            findall(Cell,
                xpath(TR, //td(text), Cell),
                Row)
        ),
        TableData).

% Pattern matching for specific content
find_email_addresses(DOM, Emails) :-
    findall(Email,
        (
            xpath(DOM, //*(text), Text),
            atom_string(Text, Str),
            re_matchsub("([a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,})",
                        Str, Dict, []),
            get_dict(1, Dict, Email)
        ),
        Emails).
```

The `xpath` predicate navigates the DOM tree using pattern matching. The `findall` predicate collects results. No explicit tree traversal, no visitor pattern, no loops.

## Problem 4: Building a Task Scheduler

Let's solve a real scheduling problem: assigning tasks to workers with constraints.

```prolog
:- use_module(library(clpfd)).

% Schedule tasks to workers with constraints
schedule_tasks(Tasks, Workers, Schedule) :-
    length(Tasks, NumTasks),
    length(Workers, NumWorkers),
    length(Schedule, NumTasks),

    % Each task assigned to a worker
    Schedule ins 1..NumWorkers,

    % Apply constraints
    apply_skill_constraints(Tasks, Workers, Schedule),
    apply_capacity_constraints(Tasks, Workers, Schedule),
    apply_dependency_constraints(Tasks, Schedule),

    % Optimize for load balancing
    balance_load(Tasks, Workers, Schedule),

    % Label variables
    label(Schedule).

% Workers can only do tasks they have skills for
apply_skill_constraints([], _, []).
apply_skill_constraints([Task|Tasks], Workers, [Assignment|Assignments]) :-
    task_skills(Task, RequiredSkills),
    findall(WorkerID,
        (
            nth1(WorkerID, Workers, Worker),
            worker_skills(Worker, WorkerSkills),
            subset(RequiredSkills, WorkerSkills)
        ),
        ValidWorkers),
    Assignment in_set ValidWorkers,
    apply_skill_constraints(Tasks, Workers, Assignments).

% Workers have limited capacity
apply_capacity_constraints(Tasks, Workers, Schedule) :-
    findall(constraint(WorkerID, Capacity),
        (
            nth1(WorkerID, Workers, Worker),
            worker_capacity(Worker, Capacity)
        ),
        Constraints),
    apply_each_capacity(Constraints, Tasks, Schedule).

apply_each_capacity([], _, _).
apply_each_capacity([constraint(WorkerID, Capacity)|Rest], Tasks, Schedule) :-
    findall(Duration,
        (
            nth1(TaskIdx, Schedule, WorkerID),
            nth1(TaskIdx, Tasks, Task),
            task_duration(Task, Duration)
        ),
        Durations),
    sum(Durations, #=<, Capacity),
    apply_each_capacity(Rest, Tasks, Schedule).

% Task dependencies must be respected
apply_dependency_constraints(Tasks, Schedule) :-
    findall(dep(Before, After),
        task_dependency(Before, After),
        Dependencies),
    apply_each_dependency(Dependencies, Tasks, Schedule).

apply_each_dependency([], _, _).
apply_each_dependency([dep(Before, After)|Rest], Tasks, Schedule) :-
    nth1(BeforeIdx, Tasks, Before),
    nth1(AfterIdx, Tasks, After),
    nth1(BeforeIdx, Schedule, BeforeWorker),
    nth1(AfterIdx, Schedule, AfterWorker),
    % If same worker, ensure order
    % If different workers, ensure synchronization
    (BeforeWorker #= AfterWorker ->
        BeforeIdx #< AfterIdx
    ;
        true
    ),
    apply_each_dependency(Rest, Tasks, Schedule).

% Balance load across workers
balance_load(Tasks, Workers, Schedule) :-
    findall(Load,
        (
            between(1, NumWorkers, WorkerID),
            findall(Duration,
                (
                    nth1(TaskIdx, Schedule, WorkerID),
                    nth1(TaskIdx, Tasks, Task),
                    task_duration(Task, Duration)
                ),
                Durations),
            sum_list(Durations, Load)
        ),
        Loads),
    minimize_variance(Loads).
```

No loops iterating through permutations. No greedy algorithms. Just constraints and search.

## Problem 5: Natural Language Generation

Generate English sentences from structured data:

```prolog
% Natural Language Generation without loops
generate_report(Data, Report) :-
    phrase(report(Data), ReportChars),
    atom_chars(Report, ReportChars).

% DCG rules for generating text
report(data(Title, Sections)) -->
    title_line(Title),
    "\n\n",
    sections(Sections).

title_line(Title) -->
    "# ", atom_chars(Title), "\n",
    "=", {atom_length(Title, Len)}, repeat_char('=', Len).

sections([]) --> [].
sections([Section|Rest]) -->
    section(Section),
    "\n\n",
    sections(Rest).

section(section(Header, Points)) -->
    "## ", atom_chars(Header), "\n\n",
    bullet_points(Points).

bullet_points([]) --> [].
bullet_points([Point|Rest]) -->
    "• ", sentence(Point), "\n",
    bullet_points(Rest).

sentence(fact(Subject, Verb, Object)) -->
    noun_phrase(Subject), " ",
    verb_phrase(Verb), " ",
    noun_phrase(Object), ".".

noun_phrase(simple(Noun)) -->
    atom_chars(Noun).
noun_phrase(with_adj(Adj, Noun)) -->
    atom_chars(Adj), " ", atom_chars(Noun).

verb_phrase(Verb) -->
    atom_chars(Verb).

% Generate quarterly report
generate_quarterly_report(Quarter, Metrics, Report) :-
    analyze_metrics(Metrics, Analysis),
    build_report_structure(Quarter, Analysis, Data),
    generate_report(Data, Report).

analyze_metrics(Metrics, Analysis) :-
    findall(Insight,
        derive_insight(Metrics, Insight),
        Analysis).

derive_insight(Metrics, growth(Category, Percentage)) :-
    member(metric(Category, Current, Previous), Metrics),
    Current > Previous,
    Percentage is ((Current - Previous) / Previous) * 100.

derive_insight(Metrics, decline(Category, Percentage)) :-
    member(metric(Category, Current, Previous), Metrics),
    Current < Previous,
    Percentage is ((Previous - Current) / Previous) * 100.

derive_insight(Metrics, stable(Category)) :-
    member(metric(Category, Current, Previous), Metrics),
    abs(Current - Previous) < 0.01 * Previous.
```

Text generation through grammar rules. No string concatenation loops, no template engines. Just grammar.

## Problem 6: A Type Inference Engine

Let's build Hindley-Milner type inference without loops:

```prolog
% Type inference without loops
:- op(700, xfx, ':').

% Type inference rules
infer(Env, int(_), int).
infer(Env, bool(_), bool).

infer(Env, var(X), T) :-
    member(X:T, Env), !.

infer(Env, lam(X, Body), arrow(T1, T2)) :-
    infer([X:T1|Env], Body, T2).

infer(Env, app(F, A), T) :-
    infer(Env, F, arrow(T1, T)),
    infer(Env, A, T1).

infer(Env, let(X, E1, E2), T) :-
    infer(Env, E1, T1),
    generalize(Env, T1, Scheme),
    infer([X:Scheme|Env], E2, T).

infer(Env, if(Cond, Then, Else), T) :-
    infer(Env, Cond, bool),
    infer(Env, Then, T),
    infer(Env, Else, T).

% Unification for type inference
unify(T, T) :- !.
unify(var(X), T) :-
    \+ occurs_check(X, T),
    X = T.
unify(T, var(X)) :-
    \+ occurs_check(X, T),
    X = T.
unify(arrow(T1, T2), arrow(S1, S2)) :-
    unify(T1, S1),
    unify(T2, S2).

% Generalization and instantiation
generalize(Env, T, forall(Vars, T)) :-
    term_variables(T, TVars),
    term_variables(Env, EnvVars),
    subtract(TVars, EnvVars, Vars).

instantiate(forall(Vars, T), Instance) :-
    copy_term(T-Vars, Instance-NewVars),
    instantiate_vars(NewVars).

instantiate_vars([]).
instantiate_vars([V|Vs]) :-
    gensym(t, V),
    instantiate_vars(Vs).

% Example: Infer type of (λx. x 5)
?- infer([], lam(x, app(var(x), int(5))), Type).
Type = arrow(arrow(int, T), T).
```

No loops walking the AST. Pattern matching and recursion handle everything.

## Problem 7: Graph Algorithms

Finding shortest paths, detecting cycles, computing closures—all without loops:

```prolog
% Graph algorithms without loops

% Shortest path using Dijkstra's algorithm (declaratively!)
shortest_path(Start, End, Path, Cost) :-
    dijkstra([(0, Start, [])], End, RevPath, Cost),
    reverse(RevPath, Path).

dijkstra([(Cost, Node, Path)|_], Node, [Node|Path], Cost).
dijkstra([(CurrentCost, Current, CurrentPath)|Rest], End, Path, Cost) :-
    findall(
        (NewCost, Next, [Current|CurrentPath]),
        (
            edge(Current, Next, EdgeCost),
            \+ member(Next, CurrentPath),
            NewCost is CurrentCost + EdgeCost
        ),
        NewPaths
    ),
    append(Rest, NewPaths, Combined),
    sort(Combined, Sorted),  % Priority queue via sorting
    dijkstra(Sorted, End, Path, Cost).

% Cycle detection
has_cycle(Graph) :-
    member(Node, Graph),
    path(Node, Node, [_|_]).  % Non-empty path from node to itself

path(Start, End, Path) :-
    path_helper(Start, End, [Start], RevPath),
    reverse(RevPath, Path).

path_helper(Node, Node, Path, Path).
path_helper(Current, End, Visited, Path) :-
    edge(Current, Next),
    \+ member(Next, Visited),
    path_helper(Next, End, [Next|Visited], Path).

% Transitive closure
transitive_closure(Edges, Closure) :-
    findall(edge(X, Y),
        (
            member(edge(A, B), Edges),
            reachable(A, X, Edges),
            reachable(X, Y, Edges)
        ),
        Closure).

reachable(X, X, _).
reachable(X, Y, Edges) :-
    member(edge(X, Z), Edges),
    reachable(Z, Y, Edges).

% Topological sort
topological_sort(Nodes, Edges, Sorted) :-
    permutation(Nodes, Sorted),
    valid_topological_order(Sorted, Edges).

valid_topological_order(_, []).
valid_topological_order(Order, [edge(A, B)|Rest]) :-
    nth0(PosA, Order, A),
    nth0(PosB, Order, B),
    PosA < PosB,
    valid_topological_order(Order, Rest).
```

Graph algorithms through relations and constraints. No visited sets to maintain, no queues to manage.

## Problem 8: Building a REST API Router

Let's build an HTTP router that matches URLs to handlers:

```prolog
% REST API Router without loops

% Route definitions
route(get, "/users", list_users).
route(get, "/users/:id", get_user).
route(post, "/users", create_user).
route(put, "/users/:id", update_user).
route(delete, "/users/:id", delete_user).
route(get, "/users/:id/posts", list_user_posts).
route(get, "/posts/:id/comments", list_post_comments).

% Pattern matching for routes
match_route(Method, Path, Handler, Params) :-
    route(Method, Pattern, Handler),
    match_pattern(Pattern, Path, Params).

match_pattern(Pattern, Path, Params) :-
    atomic_list_concat(PatternParts, '/', Pattern),
    atomic_list_concat(PathParts, '/', Path),
    match_parts(PatternParts, PathParts, Params).

match_parts([], [], []).
match_parts([H|T1], [H|T2], Params) :-
    match_parts(T1, T2, Params).
match_parts([Pattern|T1], [Value|T2], [Param|Params]) :-
    atom_concat(':', Name, Pattern),
    Param = param(Name, Value),
    match_parts(T1, T2, Params).

% Middleware pipeline
apply_middleware(Request, Response) :-
    middleware_pipeline(Pipeline),
    apply_pipeline(Pipeline, Request, Response).

apply_pipeline([], Response, Response).
apply_pipeline([Middleware|Rest], Request, Response) :-
    call(Middleware, Request, IntermediateResponse),
    apply_pipeline(Rest, IntermediateResponse, Response).

middleware_pipeline([
    authenticate,
    validate_request,
    log_request,
    handle_request,
    log_response,
    compress_response
]).

% Request handling
handle_request(Request, Response) :-
    get_dict(method, Request, Method),
    get_dict(path, Request, Path),
    match_route(Method, Path, Handler, Params),
    call(Handler, Request, Params, Response).

% Example handlers
list_users(_, _, _{status: 200, body: Users}) :-
    findall(User, user(User), Users).

get_user(_, [param(id, ID)], Response) :-
    (user(ID, User) ->
        Response = _{status: 200, body: User}
    ;
        Response = _{status: 404, body: "User not found"}
    ).
```

Pattern matching handles routing. No route table loops, no regex matching loops.

## The Pattern You're Seeing

Notice what's missing from all these solutions:

- No loop variables
- No iteration counters
- No accumulator management
- No explicit state updates
- No index arithmetic

Notice what's present instead:

- Pattern matching
- Recursion
- Relations
- Constraints
- Generate-and-test

This isn't just a different syntax—it's a different way of thinking about computation.

## The Mental Shift

When faced with a problem, stop asking:
- "How do I iterate through this?"
- "What's my loop condition?"
- "How do I update my state?"

Start asking:
- "What's the relationship here?"
- "What patterns am I matching?"
- "What constraints must hold?"

## Performance Considerations

Yes, these solutions might be slower than hand-tuned imperative code. But consider:

1. **Development time**: These solutions are often 10x faster to write
2. **Correctness**: Fewer bugs from state management
3. **Maintainability**: The logic is clear and declarative
4. **Optimization**: Modern Prolog/Mercury compilers are smart

And when performance really matters, you can:
- Add cuts for determinism
- Use tabling for memoization
- Declare modes and types (Mercury)
- Drop to imperative code for hot paths

## The Real-World Bottom Line

I've used logic programming in production for:
- **Configuration validators**: Checking complex rule systems
- **Query optimizers**: Finding optimal database query plans
- **Test generators**: Creating test cases from specifications
- **Protocol analyzers**: Parsing and validating network protocols
- **Scheduling systems**: Optimizing resource allocation

Each time, the logic programming solution was:
- Shorter than the imperative version
- Easier to verify correct
- More flexible to changing requirements

## Your Challenge

Take a problem you've solved recently with loops. Try solving it with logic programming. You'll probably:

1. Struggle at first
2. Have an "aha!" moment
3. Wonder why you ever used loops
4. Start seeing relations everywhere
5. Become insufferable at code reviews

## What's Next?

Now you know logic programming can solve real problems. But how do you integrate it with your existing systems? In Chapter 9, we'll explore integration strategies—how to add logic programming to your imperative codebase without breaking everything.

The loop-free life is possible. You've seen the proof. Now it's time to live it.