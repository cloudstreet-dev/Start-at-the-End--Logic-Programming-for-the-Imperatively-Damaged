# Chapter 9: Integration Strategies

## Living in Both Worlds

Unless you're starting a greenfield project in a logic programming monastery, you need to integrate logic programming with existing systems. This chapter is about peaceful coexistence—how to add logic to your imperative codebase without starting a war.

Good news: Logic programming plays well with others. Bad news: You'll need to think about boundaries, data conversion, and managing two different paradigms in one system.

## Strategy 1: The Microservice Approach

The cleanest separation: logic programming as a service.

### Architecture

```yaml
# docker-compose.yml
version: '3.8'
services:
  web-api:
    image: node:16
    ports:
      - "3000:3000"
    environment:
      PROLOG_SERVICE_URL: http://prolog-service:8080

  prolog-service:
    build: ./prolog-service
    ports:
      - "8080:8080"
    volumes:
      - ./rules:/app/rules

  database:
    image: postgres:14
    environment:
      POSTGRES_DB: myapp
```

### The Prolog Service

```prolog
% server.pl - SWI-Prolog HTTP server
:- use_module(library(http/thread_httpd)).
:- use_module(library(http/http_dispatch)).
:- use_module(library(http/http_json)).
:- use_module(library(http/http_cors)).

% Enable CORS for browser clients
:- set_setting(http:cors, [*]).

% Start server
server(Port) :-
    http_server(http_dispatch, [port(Port)]).

% Route definitions
:- http_handler('/health', health_check, []).
:- http_handler('/validate', validate_rules, [method(post)]).
:- http_handler('/recommend', get_recommendations, [method(post)]).
:- http_handler('/solve', solve_constraint, [method(post)]).

% Health check endpoint
health_check(_Request) :-
    cors_enable,
    reply_json_dict(_{status: "healthy", service: "prolog-rules-engine"}).

% Validate business rules
validate_rules(Request) :-
    cors_enable,
    http_read_json_dict(Request, Data),
    validate_business_logic(Data, Result),
    reply_json_dict(Result).

validate_business_logic(Data, _{valid: Valid, errors: Errors}) :-
    findall(Error,
        check_rule_violation(Data, Error),
        Errors),
    (Errors = [] -> Valid = true ; Valid = false).

% Recommendation engine
get_recommendations(Request) :-
    cors_enable,
    http_read_json_dict(Request, Data),
    get_dict(user_id, Data, UserID),
    get_dict(context, Data, Context),
    findall(
        _{item: Item, score: Score, reason: Reason},
        recommend(UserID, Context, Item, Score, Reason),
        Recommendations
    ),
    sort_by_score(Recommendations, Sorted),
    take(10, Sorted, Top10),
    reply_json_dict(_{recommendations: Top10}).

% Constraint solver endpoint
solve_constraint(Request) :-
    cors_enable,
    http_read_json_dict(Request, Data),
    get_dict(constraints, Data, Constraints),
    get_dict(variables, Data, Variables),
    solve_csp(Constraints, Variables, Solution),
    reply_json_dict(_{solution: Solution}).
```

### The Client Side (Node.js)

```javascript
// prolog-client.js
const axios = require('axios');

class PrologService {
    constructor(baseURL) {
        this.client = axios.create({
            baseURL,
            timeout: 5000,
            headers: {'Content-Type': 'application/json'}
        });
    }

    async validateRules(data) {
        try {
            const response = await this.client.post('/validate', data);
            return response.data;
        } catch (error) {
            console.error('Prolog service error:', error);
            // Fallback to simple validation
            return this.fallbackValidation(data);
        }
    }

    async getRecommendations(userId, context) {
        const response = await this.client.post('/recommend', {
            user_id: userId,
            context: context
        });
        return response.data.recommendations;
    }

    async solveConstraints(problem) {
        const response = await this.client.post('/solve', problem);
        return response.data.solution;
    }

    // Fallback for when Prolog service is down
    fallbackValidation(data) {
        // Simple imperative validation
        const errors = [];
        if (!data.amount || data.amount <= 0) {
            errors.push('Invalid amount');
        }
        return {valid: errors.length === 0, errors};
    }
}

// Usage
const prolog = new PrologService(process.env.PROLOG_SERVICE_URL);

app.post('/api/transaction', async (req, res) => {
    const validation = await prolog.validateRules(req.body);

    if (!validation.valid) {
        return res.status(400).json({errors: validation.errors});
    }

    // Continue with transaction processing
    const transaction = await processTransaction(req.body);
    res.json(transaction);
});
```

## Strategy 2: Embedded Logic (FFI Approach)

For tighter integration, embed logic programming directly in your application.

### SWI-Prolog Embedded in C/C++

```c
// embedded_prolog.c
#include <SWI-Prolog.h>
#include <stdio.h>
#include <string.h>

// Initialize Prolog engine
int init_prolog(int argc, char **argv) {
    return PL_initialise(argc, argv);
}

// Call Prolog predicate from C
int validate_transaction(double amount, const char* type, char* result) {
    predicate_t pred;
    term_t args;
    int rval;

    pred = PL_predicate("validate_transaction", 3, "user");
    args = PL_new_term_refs(3);

    PL_put_float(args, amount);
    PL_put_atom_chars(args + 1, type);

    qid_t qid = PL_open_query(NULL, PL_Q_NORMAL, pred, args);

    if (PL_next_solution(qid)) {
        char* validation_result;
        PL_get_atom_chars(args + 2, &validation_result);
        strcpy(result, validation_result);
        rval = 1;
    } else {
        rval = 0;
    }

    PL_close_query(qid);
    return rval;
}

// Complex query with multiple results
int find_recommendations(const char* user_id, recommendation_t* results, int max_results) {
    predicate_t pred;
    term_t args;
    int count = 0;

    pred = PL_predicate("recommend", 3, "user");
    args = PL_new_term_refs(3);

    PL_put_atom_chars(args, user_id);

    qid_t qid = PL_open_query(NULL, PL_Q_NORMAL, pred, args);

    while (PL_next_solution(qid) && count < max_results) {
        char *item, *reason;
        double score;

        PL_get_atom_chars(args + 1, &item);
        PL_get_float(args + 2, &score);

        results[count].item = strdup(item);
        results[count].score = score;
        count++;
    }

    PL_close_query(qid);
    return count;
}
```

### Mercury Compiled as Library

```mercury
% mercury_lib.m - Compile to shared library
:- module mercury_lib.
:- interface.

:- pred validate_input(string::in, validation_result::out) is det.
:- pred optimize_schedule(list(task)::in, schedule::out) is det.

% Export to C
:- pragma foreign_export("C", validate_input(in, out),
    "mercury_validate_input").
:- pragma foreign_export("C", optimize_schedule(in, out),
    "mercury_optimize_schedule").

:- implementation.

validate_input(Input, Result) :-
    ( if passes_validation(Input) then
        Result = valid(Input)
    else
        get_validation_errors(Input, Errors),
        Result = invalid(Errors)
    ).
```

### Python with pyswip

```python
# python_prolog_integration.py
from pyswip import Prolog
import json
from functools import lru_cache

class PrologReasoner:
    def __init__(self, knowledge_base_path):
        self.prolog = Prolog()
        self.prolog.consult(knowledge_base_path)

    def assert_fact(self, fact):
        """Add a new fact to the knowledge base"""
        self.prolog.assertz(fact)

    def retract_fact(self, fact):
        """Remove a fact from the knowledge base"""
        self.prolog.retract(fact)

    @lru_cache(maxsize=1000)
    def query(self, query_string):
        """Execute a Prolog query with caching"""
        return list(self.prolog.query(query_string))

    def validate_rules(self, data):
        """Validate data against business rules"""
        # Convert Python dict to Prolog terms
        facts = self._dict_to_prolog_facts(data)

        # Assert temporary facts
        for fact in facts:
            self.prolog.assertz(fact)

        try:
            # Run validation
            violations = list(self.prolog.query("violation(X)"))
            return len(violations) == 0, violations
        finally:
            # Clean up temporary facts
            for fact in facts:
                self.prolog.retract(fact)

    def _dict_to_prolog_facts(self, data):
        """Convert Python dictionary to Prolog facts"""
        facts = []
        for key, value in data.items():
            if isinstance(value, (int, float)):
                facts.append(f"data({key}, {value})")
            elif isinstance(value, str):
                facts.append(f"data({key}, '{value}')")
            elif isinstance(value, list):
                for item in value:
                    facts.append(f"data_list({key}, {item})")
        return facts

# Usage in Flask application
from flask import Flask, request, jsonify

app = Flask(__name__)
reasoner = PrologReasoner('business_rules.pl')

@app.route('/api/validate', methods=['POST'])
def validate():
    data = request.json
    is_valid, violations = reasoner.validate_rules(data)

    if is_valid:
        return jsonify({'status': 'valid'})
    else:
        return jsonify({
            'status': 'invalid',
            'violations': violations
        }), 400
```

## Strategy 3: Hybrid Architecture

Sometimes you need logic programming for some components and imperative for others.

### The Rule Engine Pattern

```python
# hybrid_system.py
class HybridRuleEngine:
    def __init__(self):
        self.prolog = Prolog()
        self.prolog.consult('rules.pl')
        self.cache = {}
        self.metrics = MetricsCollector()

    def process_request(self, request):
        # Fast path: Check cache
        cache_key = self._get_cache_key(request)
        if cache_key in self.cache:
            self.metrics.record_cache_hit()
            return self.cache[cache_key]

        # Logic programming for complex rules
        with self.metrics.timer('prolog_inference'):
            decision = self._apply_logic_rules(request)

        # Imperative post-processing
        result = self._post_process(decision, request)

        # Cache the result
        self.cache[cache_key] = result

        return result

    def _apply_logic_rules(self, request):
        # Convert request to Prolog facts
        self._assert_request_facts(request)

        # Run inference
        solutions = list(self.prolog.query(
            f"process_request({request.id}, Decision)"
        ))

        # Clean up facts
        self._retract_request_facts(request)

        return solutions[0]['Decision'] if solutions else 'default'

    def _post_process(self, decision, request):
        # Imperative code for performance-critical parts
        if decision == 'approve':
            return self._fast_approval_path(request)
        elif decision == 'review':
            return self._queue_for_review(request)
        else:
            return self._reject_with_reason(decision, request)
```

### The Pipeline Pattern

```javascript
// pipeline_pattern.js
class ProcessingPipeline {
    constructor() {
        this.stages = [
            new DataValidation(),      // Imperative
            new PrologRuleEngine(),     // Logic
            new MLScoring(),            // Imperative (ML model)
            new PrologConstraintSolver(), // Logic
            new ResultFormatter()       // Imperative
        ];
    }

    async process(input) {
        let result = input;

        for (const stage of this.stages) {
            result = await stage.process(result);

            if (result.shouldStop) {
                break;
            }
        }

        return result;
    }
}

class PrologRuleEngine {
    async process(data) {
        // Call Prolog service for rule processing
        const rules_result = await axios.post(
            'http://prolog-service/rules',
            data
        );

        return {
            ...data,
            rules: rules_result.data,
            shouldStop: rules_result.data.violation !== null
        };
    }
}

class PrologConstraintSolver {
    async process(data) {
        // Only run if we have constraints to solve
        if (!data.constraints) {
            return data;
        }

        const solution = await axios.post(
            'http://prolog-service/solve',
            {
                variables: data.variables,
                constraints: data.constraints
            }
        );

        return {
            ...data,
            solution: solution.data
        };
    }
}
```

## Strategy 4: Domain-Specific Languages (DSLs)

Create a DSL that compiles to logic programming.

### Business Rule DSL

```ruby
# business_rules_dsl.rb
class RuleDSL
    def initialize
        @rules = []
        @facts = []
    end

    def rule(name, &block)
        rule_builder = RuleBuilder.new(name)
        rule_builder.instance_eval(&block)
        @rules << rule_builder.to_prolog
    end

    def fact(predicate, *args)
        @facts << "#{predicate}(#{args.join(', ')})."
    end

    def compile_to_prolog
        (@facts + @rules).join("\n")
    end
end

class RuleBuilder
    def initialize(name)
        @name = name
        @conditions = []
        @conclusion = nil
    end

    def when(*conditions)
        @conditions = conditions
    end

    def then(conclusion)
        @conclusion = conclusion
    end

    def to_prolog
        conditions_str = @conditions.join(", ")
        "#{@conclusion} :- #{conditions_str}."
    end
end

# Usage: Business-friendly DSL
rules = RuleDSL.new

rules.fact :customer_type, "alice", "premium"
rules.fact :purchase_amount, "alice", 1000

rules.rule "Premium Discount" do
    when "customer_type(Customer, premium)",
         "purchase_amount(Customer, Amount)",
         "Amount > 500"
    then "discount(Customer, 0.2)"
end

rules.rule "Bulk Discount" do
    when "purchase_amount(Customer, Amount)",
         "Amount > 1000"
    then "discount(Customer, 0.15)"
end

# Compile to Prolog
prolog_code = rules.compile_to_prolog
File.write("generated_rules.pl", prolog_code)

# Execute with Prolog
result = `swipl -g "consult('generated_rules.pl'), discount(alice, D), write(D), halt." -t 'halt(1).'`
```

### Configuration as Logic

```yaml
# config_rules.yaml
rules:
  - name: age_restriction
    if:
      - age < 18
      - content_rating = 'R'
    then: deny_access

  - name: premium_features
    if:
      - subscription = 'premium'
    then: enable_all_features

  - name: rate_limiting
    if:
      - requests_per_minute > 100
      - subscription != 'enterprise'
    then: throttle

facts:
  - user(john, age:25, subscription:basic)
  - user(jane, age:17, subscription:premium)
  - content(movie1, rating:'PG')
  - content(movie2, rating:'R')
```

```python
# yaml_to_prolog.py
import yaml

def compile_yaml_to_prolog(yaml_file):
    with open(yaml_file) as f:
        config = yaml.safe_load(f)

    prolog_code = []

    # Convert facts
    for fact in config.get('facts', []):
        prolog_code.append(parse_fact(fact))

    # Convert rules
    for rule in config.get('rules', []):
        prolog_code.append(compile_rule(rule))

    return '\n'.join(prolog_code)

def compile_rule(rule):
    conditions = ' , '.join(rule['if'])
    conclusion = rule['then']
    return f"{conclusion} :- {conditions}."
```

## Strategy 5: Gradual Migration

Moving an existing system to logic programming incrementally.

### Stage 1: Shadow Mode

```python
# shadow_mode.py
class ShadowLogicSystem:
    def __init__(self, existing_system, logic_system):
        self.existing = existing_system
        self.logic = logic_system
        self.comparison_logger = ComparisonLogger()

    def process(self, request):
        # Run both systems
        existing_result = self.existing.process(request)

        try:
            logic_result = self.logic.process(request)

            # Compare results
            if self._results_differ(existing_result, logic_result):
                self.comparison_logger.log_difference(
                    request, existing_result, logic_result
                )
        except Exception as e:
            self.comparison_logger.log_error(request, e)

        # Always return existing system result (shadow mode)
        return existing_result

    def get_accuracy_report(self):
        return self.comparison_logger.generate_report()
```

### Stage 2: Canary Deployment

```python
# canary_deployment.py
class CanaryRouter:
    def __init__(self, legacy_system, logic_system, canary_percentage=5):
        self.legacy = legacy_system
        self.logic = logic_system
        self.canary_percentage = canary_percentage

    def route_request(self, request):
        if self._should_use_canary(request):
            try:
                return self.logic.process(request)
            except Exception as e:
                # Fallback to legacy on error
                logger.error(f"Logic system failed: {e}")
                return self.legacy.process(request)
        else:
            return self.legacy.process(request)

    def _should_use_canary(self, request):
        # Route percentage of traffic to new system
        return hash(request.id) % 100 < self.canary_percentage

    def increase_canary_traffic(self, increment=5):
        self.canary_percentage = min(100, self.canary_percentage + increment)
```

## Best Practices for Integration

### 1. Define Clear Boundaries

```python
# boundaries.py
class LogicBoundary:
    """Clear interface between imperative and logic code"""

    def to_logic_format(self, python_data):
        """Convert Python data to Prolog terms"""
        if isinstance(python_data, dict):
            return self._dict_to_compound(python_data)
        elif isinstance(python_data, list):
            return self._list_to_prolog_list(python_data)
        else:
            return self._atom_to_prolog(python_data)

    def from_logic_format(self, prolog_term):
        """Convert Prolog terms to Python data"""
        # Implementation
        pass

    def validate_input(self, data):
        """Ensure data is valid for logic system"""
        # Implementation
        pass

    def validate_output(self, result):
        """Ensure logic system output is valid"""
        # Implementation
        pass
```

### 2. Handle Impedance Mismatch

```javascript
// impedance_mismatch.js
class DataTranslator {
    // JavaScript objects to Prolog facts
    objectToFacts(obj, prefix = '') {
        const facts = [];

        for (const [key, value] of Object.entries(obj)) {
            const factName = prefix ? `${prefix}_${key}` : key;

            if (typeof value === 'object' && !Array.isArray(value)) {
                facts.push(...this.objectToFacts(value, factName));
            } else if (Array.isArray(value)) {
                value.forEach((item, index) => {
                    facts.push(`${factName}(${index}, ${this.valueToProlog(item)}).`);
                });
            } else {
                facts.push(`${factName}(${this.valueToProlog(value)}).`);
            }
        }

        return facts;
    }

    valueToProlog(value) {
        if (typeof value === 'string') {
            return `'${value}'`;
        } else if (typeof value === 'boolean') {
            return value ? 'true' : 'false';
        } else {
            return value;
        }
    }
}
```

### 3. Error Handling Across Paradigms

```python
# error_handling.py
class LogicSystemWrapper:
    def __init__(self, prolog_client):
        self.client = prolog_client

    def safe_query(self, query, fallback=None):
        try:
            return self.client.query(query)
        except PrologError as e:
            if e.type == 'undefined_predicate':
                logger.warning(f"Undefined predicate: {e}")
                return fallback or []
            elif e.type == 'instantiation_error':
                logger.error(f"Variable not bound: {e}")
                raise ValueError("Invalid query parameters")
            else:
                logger.error(f"Prolog error: {e}")
                raise
        except TimeoutError:
            logger.error("Prolog query timeout")
            if fallback is not None:
                return fallback
            raise
```

### 4. Performance Optimization

```python
# performance.py
class OptimizedLogicInterface:
    def __init__(self):
        self.prolog = Prolog()
        self.fact_cache = FactCache()
        self.query_cache = QueryCache(ttl=60)

    def batch_assert_facts(self, facts):
        """Assert multiple facts efficiently"""
        # Group facts by predicate for better indexing
        grouped = defaultdict(list)
        for fact in facts:
            predicate = fact.split('(')[0]
            grouped[predicate].append(fact)

        # Assert in optimal order
        for predicate in sorted(grouped.keys()):
            for fact in grouped[predicate]:
                self.prolog.assertz(fact)

    def cached_query(self, query):
        """Cache query results"""
        cache_key = hash(query)

        if cache_key in self.query_cache:
            return self.query_cache[cache_key]

        result = list(self.prolog.query(query))
        self.query_cache[cache_key] = result
        return result
```

## Common Integration Patterns

### The Advisor Pattern
Logic system provides recommendations, imperative system makes decisions.

### The Validator Pattern
Logic system validates, imperative system executes.

### The Generator Pattern
Logic system generates possibilities, imperative system selects.

### The Constraint Pattern
Logic system defines constraints, imperative system optimizes within them.

## What's Next?

Integration is just the beginning. Once logic programming is part of your system, you can start doing truly magical things. In Chapter 10, we'll explore meta-programming—programs that write programs, rules that modify rules, and other dark arts that will make your coworkers question reality.

You've bridged two worlds. Now let's bend them.