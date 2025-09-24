# Chapter 7: Choosing Your Weapon

## The Right Tool for the Right Job

You've learned three different approaches to logic programming. Now comes the hard part: knowing when to use which one. This chapter is your field guide to making that choice, complete with real-world scenarios, gotchas, and war stories from the trenches.

## The Quick Decision Matrix

Before we dive deep, here's your cheat sheet:

| Scenario | Best Choice | Why |
|----------|------------|-----|
| Natural language processing | Prolog | DCGs and established libraries |
| Mission-critical systems | Mercury | Type safety and determinism |
| Embedded DSL in existing app | miniKanren | Lives in your language |
| Constraint solving | Prolog/Mercury | Mature constraint libraries |
| Program synthesis | miniKanren | Bidirectional execution |
| Compiler writing | Mercury | Types and performance |
| Rapid prototyping | Prolog | No declarations needed |
| Teaching logic programming | miniKanren | Minimal concepts |
| Large team development | Mercury | Types enable refactoring |
| AI/Expert systems | Prolog | 50 years of AI libraries |

But the real world is messier than matrices. Let's dig deeper.

## Scenario 1: Building a Rules Engine for a Financial System

**The Requirements:**
- Process thousands of business rules
- Audit trail for every decision
- Must integrate with Java enterprise system
- Zero tolerance for runtime errors
- Team of 20 developers, varying skill levels

**The Choice: Mercury**

```mercury
:- type transaction
    --->    transaction(
                id          :: string,
                amount      :: float,
                account     :: account_id,
                timestamp   :: timestamp,
                type        :: transaction_type
            ).

:- pred validate_transaction(transaction::in, validation_result::out) is det.
validate_transaction(Trans, Result) :-
    check_amount_limits(Trans, AmountResult),
    check_account_status(Trans, AccountResult),
    check_fraud_patterns(Trans, FraudResult),
    combine_results([AmountResult, AccountResult, FraudResult], Result).

:- pred audit_decision(transaction::in, validation_result::in, io::di, io::uo) is det.
% Every decision is logged with full justification
```

**Why Mercury Wins:**
- Type system catches errors at compile time
- Determinism declarations prevent unexpected multiple results
- Compiles to JVM for enterprise integration
- Mode system ensures data flows correctly
- Large team can refactor safely with types

**Why Not the Others:**
- Prolog: Runtime type errors in production = career errors
- miniKanren: No types, poor performance, not production-ready

## Scenario 2: Building a Chatbot's Natural Language Understanding

**The Requirements:**
- Parse natural language queries
- Extract intents and entities
- Handle ambiguous grammar
- Rapid iteration on grammar rules
- Integration with Python ML pipeline

**The Choice: Prolog (SWI-Prolog specifically)**

```prolog
% DCG for parsing natural language
sentence(s(Verb, Object)) -->
    verb_phrase(Verb),
    noun_phrase(Object).

verb_phrase(vp(Verb, Modifier)) -->
    adverb(Modifier),
    verb(Verb).
verb_phrase(vp(Verb)) -->
    verb(Verb).

% Intent extraction
extract_intent(Tokens, book_flight) :-
    member(fly, Tokens),
    (member(to, Tokens) ; member(from, Tokens)).

extract_intent(Tokens, check_weather) :-
    member(weather, Tokens).

% Entity extraction with ambiguity handling
extract_entities(Tokens, Entities) :-
    findall(city(C), (member(C, Tokens), city(C)), Cities),
    findall(date(D), (member(D, Tokens), parse_date(D, _)), Dates),
    append(Cities, Dates, Entities).
```

**Why Prolog Wins:**
- DCGs are perfect for parsing
- Backtracking handles ambiguous parses naturally
- Rich NLP libraries (especially in SWI-Prolog)
- Quick iteration without type declarations
- Easy Python integration via pyswip

**Why Not the Others:**
- Mercury: Too much ceremony for rapid grammar development
- miniKanren: Lacks parsing-specific constructs like DCGs

## Scenario 3: Adding Logic Programming to Your Web App

**The Requirements:**
- Existing Ruby on Rails application
- Need rule-based product recommendations
- Can't rewrite the whole system
- Team knows Ruby, not Prolog
- Must deploy to existing infrastructure

**The Choice: miniKanren (ruby-kanren)**

```ruby
require 'mini_kanren'

class ProductRecommender
  include MiniKanren::Core

  def recommend_for_user(user_id)
    run(10, :product) do |product|
      fresh(:purchase, :category) do
        conde(
          # Similar products to past purchases
          [user_purchased(user_id, :purchase),
           product_category(:purchase, :category),
           product_category(product, :category),
           not_equal(:purchase, product)],

          # Products frequently bought together
          [user_purchased(user_id, :purchase),
           frequently_bought_together(:purchase, product)],

          # Trending in user's categories
          [user_preference(user_id, :category),
           trending_in_category(:category, product)]
        )
      end
    end
  end
end
```

**Why miniKanren Wins:**
- No new language to learn—it's just Ruby
- Deploys with your existing app
- No separate service to maintain
- Team can understand it quickly
- Good enough performance for this use case

**Why Not the Others:**
- Prolog: Requires separate service, operational complexity
- Mercury: Complete overkill, would need FFI

## Scenario 4: Research Project on Program Synthesis

**The Requirements:**
- Generate programs from input/output examples
- Explore the space of possible programs
- Need maximum flexibility
- Performance is not critical
- Publishing academic paper

**The Choice: miniKanren**

```scheme
(define (synthesize-program examples)
  (run 1 (prog)
    (evalo-each prog examples)))

(define (evalo-each prog examples)
  (conde
    [(== examples '())]
    [(fresh (input output rest)
       (== examples `((,input . ,output) . ,rest))
       (evalo `(,prog ,input) output)
       (evalo-each prog rest))]))

; Find a function that satisfies:
; f(0) = 1, f(1) = 1, f(2) = 2, f(3) = 6
(synthesize-program '((0 . 1) (1 . 1) (2 . 2) (3 . 6)))
; => (lambda (n) (if (< n 2) 1 (* n (f (- n 1)))))
```

**Why miniKanren Wins:**
- Designed for program synthesis
- Maximum bidirectionality
- Clean theoretical foundation for papers
- The community cares about this problem
- Interleaving search finds solutions others miss

**Why Not the Others:**
- Prolog: Depth-first search gets stuck
- Mercury: Types prevent generating arbitrary programs

## The Domain-Specific Guidelines

### Compiler and Type Checker Development

**Choose Mercury** when:
- Building production compilers
- Need exhaustiveness checking
- Want to prove correctness properties

**Choose Prolog** when:
- Prototyping language designs
- Building DSL processors
- Working with dynamic types

**Choose miniKanren** when:
- Researching type inference algorithms
- Building bidirectional type checkers

### Constraint Satisfaction Problems

**Choose Prolog** when:
- Need mature constraint libraries (CLP(FD), CLP(R))
- Solving scheduling, planning, optimization
- Industrial strength required

**Choose Mercury** when:
- Constraints are part of larger typed system
- Need to prove constraint solver correctness

**Choose miniKanren** when:
- Exploring novel constraint systems
- Need pure relational constraints

### Database Query Engines

**Choose Prolog** when:
- Building deductive databases
- Implementing Datalog
- Need recursive queries

**Choose Mercury** when:
- Type-safe query languages
- Compile queries to efficient code

**Avoid miniKanren**:
- Performance inadequate for real databases

## The Integration Patterns

### Pattern 1: Logic as a Service

```yaml
# docker-compose.yml
services:
  web-app:
    image: node:16
    depends_on:
      - prolog-service

  prolog-service:
    image: swipl:latest
    volumes:
      - ./prolog-rules:/rules
    ports:
      - "7001:7001"
```

Use when:
- Logic component is substantial
- Team separation makes sense
- Performance isolation needed

### Pattern 2: Embedded Logic

```python
# Python with pyDatalog
from pyDatalog import pyDatalog

pyDatalog.create_terms('X,Y,Z, parent, grandparent')

parent(tom, sally)
parent(sally, john)

grandparent(X, Z) <= parent(X, Y) & parent(Y, Z)

print(grandparent(tom, Z))  # Z = john
```

Use when:
- Logic is small part of system
- Deployment simplicity matters
- Team uses single language

### Pattern 3: Compilation Target

```mercury
% Mercury module compiled to C
:- module business_rules.
:- interface.
:- export_to_c.

:- pred validate_order(order::in, bool::out) is det.
```

Use when:
- Need logic programming performance
- Embedding in existing C/C++ codebase
- Type safety across boundaries

## The Performance Reality Check

Let's solve N-Queens and see real numbers:

| N | Prolog | Mercury | miniKanren |
|---|--------|---------|------------|
| 8 | 2ms | 0.5ms | 200ms |
| 10 | 20ms | 5ms | 2000ms |
| 12 | 200ms | 50ms | 20000ms |
| 14 | 2s | 500ms | gave up |

But remember:
- Prolog with tabling: 10x faster
- Mercury with memoization: another 5x
- miniKanren with constraints: 10x faster (still slow)

## The Human Factors

### Team Expertise

**Large team, mixed experience?**
- Mercury's types guide junior developers
- Compiler catches integration errors
- Refactoring is safe

**Small expert team?**
- Prolog's flexibility shines
- Rapid iteration possible
- Meta-programming available

**Existing team, no logic experience?**
- miniKanren in their language
- Gradual introduction possible
- Familiar tooling

### Maintenance Burden

**Mercury:**
- Initial setup complex
- Once running, very stable
- Types document intent

**Prolog:**
- Easy to start
- Can become cryptic
- Needs discipline for large codebases

**miniKanren:**
- Minimal to learn
- Performance tuning hard
- Limited debugging tools

## The Decision Flowchart

```
Start: What's your primary concern?
│
├─> Correctness critical?
│   ├─> Yes: Mercury
│   └─> No: Continue
│
├─> Need specific domain libraries?
│   ├─> Yes: Check Prolog ecosystem
│   └─> No: Continue
│
├─> Embedding in existing codebase?
│   ├─> Yes: miniKanren in your language
│   └─> No: Continue
│
├─> Rapid prototyping?
│   ├─> Yes: Prolog
│   └─> No: Continue
│
├─> Research/Education?
│   ├─> Yes: miniKanren
│   └─> No: Continue
│
└─> Default: Prolog (most versatile)
```

## Real World Case Studies

### Case 1: NASA Mars Rover Planning (Prolog)
- Used Prolog for activity planning
- Backtracking essential for exploring plans
- Performance adequate with careful coding
- Success: Prolog's flexibility crucial

### Case 2: Prince XML Formatter (Mercury)
- 500,000+ lines of Mercury
- Zero runtime type errors in production
- Refactored major components safely
- Success: Types enabled team scaling

### Case 3: IU Course Scheduler (miniKanren)
- Academic course scheduling system
- Embedded in existing Racket application
- Synthesized valid schedules from constraints
- Success: Integration simplicity

## The Mistakes to Avoid

### Don't Use Prolog When:
- Type errors are unacceptable
- Team is large and changing
- Performance is microsecond-critical

### Don't Use Mercury When:
- Rapid prototyping needed
- Problem domain is highly dynamic
- Team won't embrace type discipline

### Don't Use miniKanren When:
- Performance matters at all
- Need production debugging tools
- Problem has specialized solvers

## Your Strategic Toolkit

### For the Pragmatist
**Primary:** Prolog (SWI-Prolog)
**Secondary:** miniKanren in your language
**Rationale:** Covers 90% of use cases

### For the Engineer
**Primary:** Mercury
**Secondary:** Prolog for prototypes
**Rationale:** Production-ready with escape hatch

### For the Researcher
**Primary:** miniKanren
**Secondary:** Prolog for applications
**Rationale:** Maximum flexibility and purity

## The Hybrid Approach

Sometimes, use multiple:

```python
# Python application
class RuleEngine:
    def __init__(self):
        # Quick prototyping in miniKanren
        self.prototype_rules = MiniKanren()

        # Production rules in Prolog service
        self.production_rules = PrologService()

        # Type-safe core in Mercury library
        self.core_logic = MercuryLib()
```

## Making Your Choice

Ask yourself:

1. **What's the cost of failure?**
   - High → Mercury
   - Medium → Prolog
   - Low → Any

2. **How long will this code live?**
   - Years → Mercury
   - Months → Prolog
   - Weeks → miniKanren

3. **Who will maintain it?**
   - Future strangers → Mercury
   - Your team → Prolog
   - Just you → Whatever you like

4. **What's the integration story?**
   - Standalone → Any
   - Embedded → miniKanren
   - Service → Prolog
   - Library → Mercury

## The Secret Weapon

Here's the real secret: You don't have to choose just one forever. Start with miniKanren to understand the problem. Prototype in Prolog to explore solutions. Then, if needed, implement in Mercury for production.

The languages are similar enough that porting is straightforward:

```prolog
% Prolog
append([], L, L).
append([H|T], L, [H|R]) :- append(T, L, R).
```

```mercury
% Mercury
:- pred append(list(T)::in, list(T)::in, list(T)::out) is det.
append([], L, L).
append([H|T], L, [H|R]) :- append(T, L, R).
```

```scheme
; miniKanren
(define (appendo l1 l2 out)
  (conde
    [(== '() l1) (== l2 out)]
    [(fresh (h t r)
       (== `(,h . ,t) l1)
       (== `(,h . ,r) out)
       (appendo t l2 r))]))
```

The logic is the same; only the ceremony changes.

## What's Next?

Now that you know how to choose your weapon, let's see how to wield it in battle. In Chapter 8, we'll solve real-world problems without a single for-loop in sight. We'll build parsers, solve puzzles, and maybe even generate some code.

Choose wisely, but don't agonize. The thinking matters more than the syntax, and you've already learned the hardest part: thinking relationally.

Your weapon is chosen. Time to use it.