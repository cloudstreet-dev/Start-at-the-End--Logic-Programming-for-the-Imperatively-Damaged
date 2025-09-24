# Chapter 5: miniKanren: The Minimalist's Logic Language

## Everything is a Relation

If Prolog is a Swiss Army knife and Mercury is a precision instrument, miniKanren is a single, perfectly sharp blade. Created by Dan Friedman, William Byrd, and Oleg Kiselyov, it strips logic programming down to its absolute essence:

- **No built-in arithmetic** (addition is just another relation)
- **No cut operator** (purity above all)
- **No assert/retract** (immutability rules)
- **No side effects** (not even I/O)

What's left? Pure relations, unification, and search. That's it. And somehow, that's enough to compute anything.

## The Radical Idea: Logic as a Library

miniKanren isn't a standalone language—it's embedded in host languages. There's miniKanren for:
- Scheme (the original)
- Clojure (core.logic)
- Python (pythonlogic)
- JavaScript (logic.js)
- Ruby, Haskell, Scala, Swift...

You don't learn a new syntax; you learn a new way to use your existing language.

## The Core: Just Five Operations

The entire miniKanren is built on just five core operations:

```scheme
; In Scheme miniKanren:
== ; Unification
fresh ; Introduce logic variables
conde ; Disjunction (OR)
; Conjunction (AND) is implicit via sequencing in fresh
run ; Execute the search
```

That's your whole language. Let's see them in action:

```scheme
; Unification
(run* (q) (== q 5))
; => (5)

; Fresh variables and conjunction
(run* (q)
  (fresh (x y)
    (== x 3)
    (== y 4)
    (== q (list x y))))
; => ((3 4))

; Disjunction with conde
(run* (q)
  (conde
    [(== q 'tea)]
    [(== q 'coffee)]))
; => (tea coffee)
```

No predicates to define, no facts to assert. Just relations.

## The Reasoned Schemer Way

miniKanren gained fame through "The Reasoned Schemer," a book that teaches logic programming through food puns and recursive wonder. Let's follow its style:

```scheme
; What is append? A relation between three lists.
(define (appendo l s out)
  (conde
    [(== '() l) (== s out)]
    [(fresh (a d res)
       (== `(,a . ,d) l)
       (== `(,a . ,res) out)
       (appendo d s res))]))

; Use it forwards
(run* (q) (appendo '(a b) '(c d) q))
; => ((a b c d))

; Use it backwards
(run* (q) (appendo q '(c d) '(a b c d)))
; => ((a b))

; Use it to generate
(run 6 (q)
  (fresh (x y)
    (appendo x y '(a b c))
    (== q `(,x ,y))))
; => ((() (a b c))
;     ((a) (b c))
;     ((a b) (c))
;     ((a b c) ()))
```

One definition, infinite uses. This is the miniKanren way.

## Numbers Without Numbers

Here's where miniKanren gets philosophical. Numbers aren't built-in; they're just relations:

```scheme
; Peano arithmetic: numbers as nested lists
; 0 = '()
; 1 = '(())
; 2 = '(() ())
; etc.

(define (pluso x y z)
  (conde
    [(== '() x) (== y z)]
    [(fresh (a res)
       (== `(,a . ,x) x)
       (== `(,a . ,z) z)
       (pluso x y res))]))

; 2 + 3 = ?
(run* (q) (pluso '(() ()) '(() () ()) q))
; => ((() () () () ()))  ; 5

; ? + 3 = 5
(run* (q) (pluso q '(() () ()) '(() () () () ())))
; => ((() ()))  ; 2

; Generate all pairs that sum to 3
(run 10 (q)
  (fresh (x y)
    (pluso x y '(() () ()))
    (== q `(,x ,y))))
; => All pairs (x,y) where x+y=3
```

You just implemented arithmetic through pure logic. No special operators, no built-in math. Just relations all the way down.

## The Interleaving Search

Unlike Prolog's depth-first search, miniKanren uses *interleaving* search—it explores all branches fairly:

```scheme
(define (alwayso)
  (conde
    [(== #t #t)]
    [(alwayso)]))

(define (nevero)
  (fresh (x)
    (nevero)))

; In Prolog, this would hang forever on the first branch
; In miniKanren, it finds solutions
(run 5 (q)
  (conde
    [(nevero)]     ; Infinite failure
    [(== q 1)]     ; Success
    [(alwayso) (== q 2)]  ; Infinite success with constraint
    [(== q 3)]))   ; Success
; => (1 2 3)
```

This fairness means miniKanren can find solutions even when some branches diverge. It's more complete than Prolog's strategy.

## Constraint Logic Programming, miniKanren Style

Modern miniKanren implementations include constraints:

```clojure
; In Clojure's core.logic
(use 'clojure.core.logic)
(use 'clojure.core.logic.fd)  ; Finite domain constraints

(run* [q]
  (fresh [x y]
    (fd/in x y (fd/interval 1 10))
    (fd/+ x y 10)
    (fd/< x y)
    (== q [x y])))
; => ([1 9] [2 8] [3 7] [4 6])

; Sudoku becomes elegantly simple
(defn sudoku [hints]
  (run 1 [solution]
    (== solution (make-board))
    (everyg #(fd/distinct %) (rows solution))
    (everyg #(fd/distinct %) (cols solution))
    (everyg #(fd/distinct %) (boxes solution))
    (enforce-hints hints solution)))
```

## The Power of Embedding

Because miniKanren is embedded, you can mix logic and functional programming:

```python
# Python's kanren
from kanren import run, eq, fresh, conde, var

# Mix Python functions with logic
def is_prime(n):
    return n > 1 and all(n % i != 0 for i in range(2, int(n**0.5) + 1))

x = var()
result = run(0, x,
    conde(
        [eq(x, n), lambda: is_prime(n)]
        for n in range(2, 20)
    ))
# => (2, 3, 5, 7, 11, 13, 17, 19)
```

Your host language's libraries become available to your logic programs.

## Quines and Self-Reference

miniKanren excels at self-referential programs. Here's the famous quine relation:

```scheme
(define (eval-expo exp env val)
  ; ... interpreter implementation ...
  )

(define (quine x)
  (eval-expo x '() x))

(run 1 (q) (quine q))
; => Returns a program that evaluates to itself!
```

This finds a program that, when evaluated, produces itself. Try writing that imperatively.

## The Philosophical Core

miniKanren embodies a philosophy:

1. **Relations are fundamental** - Not functions, not procedures, relations
2. **Bidirectionality is default** - Every relation works in all directions
3. **Search is fair** - No branch is privileged
4. **Purity is paramount** - No side effects, ever
5. **Less is more** - Minimalism reveals essence

## Real Code: A Type Inferencer

Let's build a type inference engine in miniKanren:

```clojure
(use 'clojure.core.logic)

(defn typeo [exp env type]
  (conde
    ; Numbers have type Int
    [(number? exp) (== type :int)]

    ; Booleans have type Bool
    [(boolean? exp) (== type :bool)]

    ; Variables look up in environment
    [(symbol? exp)
     (fresh [env-rest]
       (conda
         [(== env [[exp type] . env-rest])]
         [(== env [[_ _] . env-rest])
          (typeo exp env-rest type)]))]

    ; If expressions
    [(fresh [cond then else]
       (== exp ['if cond then else])
       (typeo cond env :bool)
       (typeo then env type)
       (typeo else env type))]

    ; Lambda expressions
    [(fresh [param body param-type body-type]
       (== exp ['fn [param] body])
       (== type [:arrow param-type body-type])
       (typeo body [[param param-type] . env] body-type))]

    ; Application
    [(fresh [func arg arg-type]
       (== exp [func arg])
       (typeo func env [:arrow arg-type type])
       (typeo arg env arg-type))]))

; Infer type
(run* [q] (typeo '(if true 1 2) [] q))
; => (:int)

; Generate well-typed programs
(run 5 [q] (typeo q [] :int))
; => (0 1 2 3 4)  ; All expressions that have type int
```

Type inference and type-driven generation in one relation. That's the power of relational thinking.

## The miniKanren Variations

The miniKanren family has evolved:

- **αKanren**: Nominal logic for dealing with names and binding
- **cKanren**: Constraint solving
- **rKanren**: Probabilistic logic programming
- **faster-miniKanren**: Optimized implementation techniques

Each adds something while keeping the minimal core intact.

## When to Reach for miniKanren

Use miniKanren when:
- **Embedding logic in existing code** - No need to switch languages
- **Exploring program synthesis** - Generate programs from specifications
- **Teaching logic programming** - The minimal core is perfect for learning
- **Research** - Its simplicity makes it ideal for experimentation
- **Bidirectional computations** - When you need maximum flexibility

Skip miniKanren when:
- **Performance is critical** - The purity has a cost
- **You need a full ecosystem** - Libraries are limited
- **Side effects are necessary** - I/O requires stepping outside miniKanren

## The Learning Path

To think in miniKanren:

1. **Forget procedures** - Everything is a relation
2. **Embrace generate-and-test** - Describe solutions, don't compute them
3. **Think bidirectionally** - Every relation should work backwards
4. **Use fresh liberally** - Logic variables are cheap
5. **Trust the search** - The interleaving will find solutions

## Advanced miniKanren: The Weird Parts

### Infinite Streams

```scheme
(define (nat n)
  (conde
    [(== n 0)]
    [(fresh (n-1)
       (nat n-1)
       (pluso n-1 '(()) n))]))

(run 10 (q) (nat q))
; => (0 1 2 3 4 5 6 7 8 9)
; Generates natural numbers lazily!
```

### The Occurs Check

```scheme
; Without occurs check (most miniKanrens):
(run* (q) (== q `(,q)))
; => Creates cyclic structure!

; With occurs check:
(run* (q) (==-check q `(,q)))
; => () ; Fails, as it should
```

### Symbolic Execution

```scheme
(run* (q)
  (fresh (x y)
    (conde
      [(== x 'a) (== y 1)]
      [(== x 'b) (== y 2)])
    (== q `(,x ,y))))
; => ((a 1) (b 2))
; Explores all execution paths symbolically
```

## The miniKanren Koan

There's a famous miniKanren program that captures its essence:

```scheme
((lambda (f) (f f))
 (lambda (f)
   (lambda (n)
     (if (zero? n)
         1
         (* n ((f f) (- n 1)))))))
```

This is factorial using only lambdas—no recursion keyword, no definitions, just pure lambda calculus. miniKanren can find this program given just input-output examples. It synthesizes the Y combinator.

## The Community and Culture

The miniKanren community is small but passionate. They value:
- **Elegance over efficiency**
- **Purity over practicality**
- **Understanding over usage**

It's more research language than production tool, and that's by design. miniKanren is about exploring the limits of relational programming.

## Your miniKanren Moment

Here's a challenge that will make you think relationally:

```scheme
; Define multiplication using only pluso
(define (multo x y z)
  ; Your task: fill this in
  ; Hint: multiplication is repeated addition
  )

; Test:
(run* (q) (multo '(() ()) '(() () ()) q))
; Should give 2 * 3 = 6
```

When you solve this, you'll have truly understood relations. You're not computing multiplication; you're describing what it means for three numbers to be in a multiplicative relationship.

## What's Next?

We've now seen three approaches to logic programming:
- **Prolog**: The practical pioneer
- **Mercury**: The type-safe engineer
- **miniKanren**: The minimalist philosopher

In the next chapter, we'll put them head-to-head. We'll solve the same problems in all three, benchmark them, and help you choose the right tool for your task.

But before you move on, appreciate what miniKanren achieved: It proved that logic programming isn't about syntax or built-in predicates. It's about a way of thinking—relationally, bidirectionally, purely. And you can take that thinking anywhere, to any language, to any problem.

Sometimes the most powerful tool is the simplest one.