# Chapter 2: Facts, Rules, and the Art of Being Declarative

## Stop Telling, Start Describing

In Chapter 1, we broke your imperative brain a little bit. Now it's time to rebuild it with a declarative mindset. Instead of writing instructions, you're going to write descriptions. Instead of algorithms, you'll write relationships. Instead of telling the computer how, you'll tell it what.

Welcome to the world of facts and rules, where your program is less like a recipe and more like a detective's notebook.

## Facts: The Atoms of Truth

Facts are the simplest thing in logic programming. They're statements that are unconditionally true in your program's universe:

```prolog
% Some facts about the world
sunny(california).
rainy(seattle).
cold(antarctica).

% Facts can have multiple arguments
loves(romeo, juliet).
loves(juliet, romeo).
hates(montague, capulet).

% Facts can represent properties
mortal(socrates).
philosopher(socrates).
greek(socrates).
```

That's it. No ceremony, no boilerplate. You're literally just stating truths.

### Your Universe, Your Rules (Well, Facts First)

The beautiful thing about facts is that you define reality. In your program's universe, these things are true because you said so:

```prolog
% In this universe, pizza is a vegetable (school lunch program approved)
vegetable(pizza).
vegetable(broccoli).
fruit(apple).

% These are the only colors that exist
color(red).
color(blue).
color(green).

% The speed of light is exactly 3
speed_of_light(3).
```

This is the Closed World Assumption in action. If you didn't state it as a fact, it's false. Pizza is a vegetable, yellow doesn't exist, and physics is simplified. You're not modeling reality; you're creating it.

## Rules: How to Derive New Truths

Facts are data. Rules are logic. Rules let you define relationships between facts:

```prolog
% Basic rule structure:
% head :- body.
% "head is true if body is true"

% Socrates is mortal because all humans are mortal
human(socrates).
mortal(X) :- human(X).

% Someone is a grandparent if they're a parent of a parent
grandparent(X, Z) :- parent(X, Y), parent(Y, Z).

% It's nice weather if it's sunny and warm
nice_weather(Place) :- sunny(Place), warm(Place).
```

The `:-` is pronounced "if" (though some people say "is implied by"). Everything after it is the condition that must be true for the head to be true.

### Variables: The Placeholders for Truth

Notice those capital letters? Those are variables. In logic programming, variables don't vary—they're placeholders that get unified with values:

```prolog
% X, Y, Z are variables (start with capital)
% socrates, apollo, pizza are atoms (start with lowercase)

likes(mary, X).  % Mary likes something (we don't know what)
likes(X, pizza). % Someone likes pizza (we don't know who)
likes(X, X).     % Someone likes themselves (narcissist detector)
```

Variables in rules are universally quantified—they mean "for all X such that..."

### Conjunction: The AND Operation

Commas in rule bodies mean AND:

```prolog
% You can drive if you have a license AND you're sober AND you have a car
can_drive(Person) :-
    has_license(Person),
    is_sober(Person),
    has_car(Person).

% A valid triangle has three sides that satisfy the triangle inequality
valid_triangle(A, B, C) :-
    A + B > C,
    B + C > A,
    A + C > B.
```

Every condition must be true for the rule to succeed.

### Disjunction: The OR Operation

Multiple rules with the same head create an OR:

```prolog
% You're happy if you're rich OR if you're in love OR if you have pizza
happy(Person) :- rich(Person).
happy(Person) :- in_love(Person).
happy(Person) :- has(Person, pizza).

% Transportation options
can_get_to_work(Person) :- has_car(Person).
can_get_to_work(Person) :- has_bike(Person).
can_get_to_work(Person) :- lives_near_transit(Person).
can_get_to_work(batman).  % Batman always finds a way
```

Prolog will try each rule in order. If one succeeds, the goal succeeds.

## The Query: Asking Questions

Now that you've described your universe, you can ask questions about it:

```prolog
% Facts
parent(tom, sally).
parent(sally, john).

% Rule
grandparent(X, Z) :- parent(X, Y), parent(Y, Z).

% Queries:
?- parent(tom, sally).
true.  % Yes, this fact exists

?- parent(sally, tom).
false. % No, this fact doesn't exist

?- grandparent(tom, john).
true.  % Derived from the rule

?- grandparent(tom, Who).
Who = john.  % Find who Tom is grandparent of

?- grandparent(Who, john).
Who = tom.  % Find who is John's grandparent

?- grandparent(X, Y).
X = tom, Y = john.  % Find all grandparent relationships
```

See how the same rule works in every direction? You're not computing grandparents; you're describing what it means to be a grandparent.

## Unification: The Magic Pattern Matcher

Unification is how logic programming matches things. It's pattern matching that works both ways:

```prolog
% Unification examples
?- X = 5.
X = 5.  % X unifies with 5

?- 5 = 5.
true.   % 5 unifies with itself

?- [H|T] = [1,2,3].
H = 1, T = [2,3].  % List pattern matching

?- [1,2,3] = [1,2,3].
true.   % Identical lists unify

?- person(Name, Age) = person(alice, 30).
Name = alice, Age = 30.  % Structure unification

?- f(X, X) = f(1, Y).
X = Y = 1.  % X must equal Y, and both equal 1
```

Unification is bidirectional equality that does pattern matching and variable binding simultaneously. It's assignment, pattern matching, and equality checking all in one.

### When Unification Fails

Unification fails when patterns don't match:

```prolog
?- 5 = 6.
false.  % Different values

?- [1,2] = [1,2,3].
false.  % Different lengths

?- f(X) = g(X).
false.  % Different functors

?- person(alice, 30) = person(alice, 25).
false.  % Different ages
```

Failure isn't an error—it's information. It tells the system to try a different path.

## Recursion: The Natural Way

In logic programming, recursion isn't a special technique—it's the natural way to express relationships:

```prolog
% Ancestor relationship (recursive)
ancestor(X, Y) :- parent(X, Y).  % Base case
ancestor(X, Y) :- parent(X, Z), ancestor(Z, Y).  % Recursive case

% List membership (recursive)
member(X, [X|_]).  % X is a member if it's the head
member(X, [_|T]) :- member(X, T).  % Or if it's in the tail

% Factorial (recursive with arithmetic)
factorial(0, 1).  % Base case
factorial(N, F) :-
    N > 0,
    N1 is N - 1,
    factorial(N1, F1),
    F is N * F1.
```

Notice: no loop constructs, no iteration variables, no state updates. Just relationships that reference themselves.

## Building Your First Real Program

Let's build a movie recommendation system using just facts and rules:

```prolog
% Facts: Movies and their properties
movie(the_matrix).
movie(inception).
movie(the_godfather).
movie(pulp_fiction).
movie(the_dark_knight).
movie(interstellar).

genre(the_matrix, scifi).
genre(the_matrix, action).
genre(inception, scifi).
genre(inception, thriller).
genre(the_godfather, crime).
genre(the_godfather, drama).
genre(pulp_fiction, crime).
genre(the_dark_knight, action).
genre(the_dark_knight, superhero).
genre(interstellar, scifi).
genre(interstellar, drama).

director(the_matrix, wachowski).
director(inception, nolan).
director(the_godfather, coppola).
director(pulp_fiction, tarantino).
director(the_dark_knight, nolan).
director(interstellar, nolan).

year(the_matrix, 1999).
year(inception, 2010).
year(the_godfather, 1972).
year(pulp_fiction, 1994).
year(the_dark_knight, 2008).
year(interstellar, 2014).

% Rules: Recommendations based on preferences
% Movies by the same director
recommends(Movie1, Movie2) :-
    director(Movie1, Dir),
    director(Movie2, Dir),
    Movie1 \= Movie2.

% Movies with shared genres
similar(Movie1, Movie2) :-
    genre(Movie1, G),
    genre(Movie2, G),
    Movie1 \= Movie2.

% Modern movies (after 2000)
modern(Movie) :-
    year(Movie, Y),
    Y > 2000.

% Classic movies (before 1980)
classic(Movie) :-
    year(Movie, Y),
    Y < 1980.

% Nolan fan detector
likes_nolan(Person) :-
    watched(Person, Movie1),
    watched(Person, Movie2),
    Movie1 \= Movie2,
    director(Movie1, nolan),
    director(Movie2, nolan).

% User watching history (facts)
watched(alice, the_matrix).
watched(alice, inception).
watched(bob, the_godfather).
watched(bob, pulp_fiction).

% Smart recommendation combining multiple factors
strongly_recommend(Person, Movie) :-
    watched(Person, Watched),
    recommends(Watched, Movie),
    \+ watched(Person, Movie),  % Haven't watched it yet
    similar(Watched, Movie).     % Extra similarity

% Query examples:
?- recommends(inception, What).
What = the_dark_knight ;
What = interstellar.

?- similar(the_matrix, X).
X = inception ;
X = the_dark_knight ;
X = interstellar.

?- strongly_recommend(alice, What).
What = interstellar ;
What = the_dark_knight.
```

Look at what we built: A recommendation system with no algorithms, no machine learning, no collaborative filtering matrices. Just facts about movies and rules about relationships.

## The Declarative Mindset

To think declaratively:

1. **Describe, don't prescribe**: Say what things are, not how to find them
2. **Think in relationships**: Everything is connected to everything else
3. **Embrace multiple solutions**: One query, many answers
4. **Let the computer search**: You describe the solution space, it explores it
5. **Failure is information**: When something doesn't match, try something else

## Common Patterns in Facts and Rules

### The Transitive Closure

Many relationships are transitive:

```prolog
% Direct connection
connected(a, b).
connected(b, c).
connected(c, d).

% Transitive closure: reachable
reachable(X, Y) :- connected(X, Y).
reachable(X, Y) :- connected(X, Z), reachable(Z, Y).
```

### The Aggregate

Sometimes you want to collect results:

```prolog
% Find all genres for a movie
movie_genres(Movie, Genres) :-
    findall(G, genre(Movie, G), Genres).

% Count how many movies a director made
director_movie_count(Director, Count) :-
    findall(M, director(M, Director), Movies),
    length(Movies, Count).
```

### The Generate and Test

First generate candidates, then test them:

```prolog
% Find movies from the 90s
nineties_movie(Movie) :-
    movie(Movie),         % Generate: get any movie
    year(Movie, Y),       % Test: check its year
    Y >= 1990,
    Y < 2000.
```

### The Helper Predicate

Break complex rules into simpler ones:

```prolog
% Main rule
valid_password(Pass) :-
    has_uppercase(Pass),
    has_lowercase(Pass),
    has_digit(Pass),
    minimum_length(Pass, 8).

% Helper predicates
has_uppercase(Pass) :- atom_chars(Pass, Chars), member(C, Chars), is_upper(C).
has_lowercase(Pass) :- atom_chars(Pass, Chars), member(C, Chars), is_lower(C).
has_digit(Pass) :- atom_chars(Pass, Chars), member(C, Chars), is_digit(C).
minimum_length(Pass, Min) :- atom_length(Pass, Len), Len >= Min.
```

## Debugging Your Declarative Programs

When your facts and rules don't work as expected:

1. **Check your facts**: Are all the base facts present?
2. **Trace the rules**: Follow the logical chain
3. **Look for typos**: `preson` instead of `person` creates a new, unrelated predicate
4. **Check variable scope**: Variables are scoped to a single rule
5. **Beware infinite recursion**: Base case must come before recursive case

```prolog
% Debugging with trace
?- trace.
true.

?- grandparent(tom, X).
   Call: (8) grandparent(tom, _1234) ? creep
   Call: (9) parent(tom, _5678) ? creep
   Exit: (9) parent(tom, sally) ? creep
   Call: (9) parent(sally, _1234) ? creep
   Exit: (9) parent(sally, john) ? creep
   Exit: (8) grandparent(tom, john) ? creep
X = john.
```

## Your Brain on Declarative Programming

After working with facts and rules, you'll notice a shift:

- You stop thinking "How do I find X?" and start thinking "What is the relationship between X and Y?"
- You stop writing loops and start writing recursive relationships
- You stop managing state and start describing properties
- You stop handling special cases and let unification handle patterns

## Exercises: Building Your Declarative Muscles

### Exercise 1: Family Tree
```prolog
% Define facts for your family tree
% Write rules for: sibling, uncle, aunt, cousin
% Query: Find all cousins of a specific person
```

### Exercise 2: Social Network
```prolog
% Facts: follows(user1, user2)
% Rules: mutual_follow, influencer (>1000 followers), connected (path exists)
% Query: Find all influencers you're connected to
```

### Exercise 3: Course Prerequisites
```prolog
% Facts: course(name), prerequisite(course1, course2)
% Rules: can_take (all prerequisites met), graduation_ready
% Query: What courses can a student take next?
```

## The Power of Declarative Thinking

When you master facts and rules, you realize something profound: Most programming is just describing relationships. The loops, the state management, the control flow—that's all implementation detail. The essence is relationships.

And once you can describe relationships clearly, the computer can figure out the rest.

## What's Next?

Now that you can think in facts and rules, you're ready to dive deep into how Prolog implements these ideas. In Chapter 3, we'll explore Prolog's specific features, its practical tools, and yes, even its impure parts (because sometimes you need to get things done).

But remember this: Every Prolog program, every Mercury module, every miniKanren relation—they all come back to facts and rules. Master these, and you've mastered the heart of logic programming.

Your imperative habits are weakening. Your declarative instincts are growing. You're starting to think backwards, and that's exactly where you need to be.