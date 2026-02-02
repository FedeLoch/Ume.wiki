# Ume Generators

Generators are the heart of Ume. They define how test cases are created and how the framework "learns" from previous executions to explore the most interesting parts of the input space.

---

## Base Class: `UmeGenerator`

All generators inherit from `UmeGenerator`. The two core methods every generator must implement (or inherit) are:
- `gen: aConstraint`: Produces a new value.
- `feed: aFeedback`: (Optional) Processes feedback from a test execution to adjust future generation.

---

## Core Generators

### 1. `UmeConstantGenerator`
The simplest generator. It always returns the same value.
- **Usage**: Useful for fixed parameters or baseline seeds.
- **Factory**: `UmeGenerator always: aValue`

```smalltalk
gen := UmeGenerator always: 42.
```

### 2. `UmeOptionsGenerator`
Picks a random value from a provided collection (Range, Array, etc.).
- **Strategy**: Pure random selection.
- **Factory**: `UmeGenerator oneOf: #(1 2 3)` or `UmeGenerator oneOf: (1 to: 100)`

```smalltalk
gen := UmeGenerator oneOf: #(true false nil).
```

### 3. `UmePointGenerator`
A specialized generator for `Point` objects.
- **Default**: Generates points in the range `(-100@ -100)` to `(100@100)`.
- **Customization**: Can fix X or Y coordinates.

```smalltalk
gen := UmePointGenerator new.
gen fixedX: 10. "All generated points will have x=10"
```

### 4. `UmeGenericGenerator`
Delegates generation and feedback handling to user-defined blocks.
- **Factory**: `UmeGenerator do: [ :props :feedback | ... ]`

```smalltalk
gen := UmeGenerator do: [ :props :feedback | 100 atRandom ].
```

---

## Object Generators

### 1. `UmeObjectGenerator`
Designed to instantiate and populate Pharo objects.
- **Logic**: Takes a class and a "then" block. It instantiates the class and lets the block configure the instance using values from sub-generators (via `props`).
- **Factory**: `UmeGenerator onceInstance: [ :inst :props | ... ] of: MyClass`

```smalltalk
gen := UmeGenerator onceInstance: [ :instance :props |
    instance 
        setPoint: (props at: 'origin') gen 
        point: (props at: 'corner') gen.
    instance 
] of: Rectangle.
```

### 2. `UmeObjectGrammarGenerator`
A hybrid that uses a grammar to define the structure of an object. It generates a derivation tree and then maps it back to a Pharo object using `asPharoObject`.

```smalltalk
gen := UmeObjectGrammarGenerator from: JSONGrammar new.
```

---

## Feedback Generators

### 1. `UmeHillClimbingGenerator`
Implements a basic local search.
- **Mechanics**: It starts with a base case. For each iteration, it applies a mutation. If the feedback is positive (e.g., better coverage or performance), it keeps the mutation as the new base; otherwise, it reverts.
- **Factory**: `UmeGenerator base: [ ... ] mutating: [ :current | ... ]`

```smalltalk
gen := UmeGenerator 
    base: [ 'seed' ] 
    mutating: [ :value :constraint :feedback |
        value copyWith: $! 
    ].
```

### 2. `UmeDyncamicSelectionGenerator`
An ensemble generator that balances multiple sub-generators.
- **Automatic Weighting**: It tracks the success rate of each sub-generator. Successful generators get their weight increased, increasing their probability of being chosen in future iterations.
- **Formula**: $P(x) = \frac{\text{weight}(x)}{\sum \text{weights}}$

```smalltalk
gen := UmeDyncamicSelectionGenerator new 
    generators: { 
        UmeGenerator always: true. 
        UmeGenerator always: false 
    }.
```

### 3. `UmeCorpusWithMutationsGenerator`
The primary engine for AFL-style fuzzer exploration.
- **Corpus**: Maintains an evolving collection of "interesting" inputs (those that improved coverage or score).
- **Heuristic**: Uses a selection heuristic (like Tournament Selection or Random) to pick a seed from the corpus.
- **Mutation Loop**: Applies multiple rounds of mutations (defined by `mutationsPerIteration`) to the chosen seed.

```smalltalk
gen := UmeCorpusWithMutationsGenerator new
    seedGenerator: (UmeGenerator always: '{"a":1}');
    mutators: { UmeByteFlipMutator new };
    mutationsPerIteration: 5.
```

---

## Grammar-Based Generators

Grammar generators produce strings that strictly follow a BNF-style grammar.

### 1. `UmeGrammarGenerator`
Standard grammar generation (Random Derivations).
- **Feedback**: It tracks which grammar rules lead to successful cases and adjusts the internal "weight" of those productions.

```smalltalk
gen := UmeGrammarGenerator new grammar: JSONGrammar new.
```

### 2. `UmeGrammarMCTSGenerator` (Advanced)
Uses **Monte Carlo Tree Search** to explore the grammar.
- **Upper Confidence Bound (UCB)**: Balances exploration and exploitation.
- **Backpropagation**: After each test, it propagates the reward up the AST.

```smalltalk
gen := UmeGrammarMCTSGenerator from: JSONGrammar new.
```

### 3. `UmeGrammarGramatronGenerator`
Inspired by the Gramatron fuzzer. It uses an automaton-based approach to generate strings.

```smalltalk
gen := UmeGrammarGramatronGenerator from: JSONGrammar new.
```

### 4. `UmeGrammarSdGenGenerator`
Focuses on "Stochastic Derivation" using weighted production rules at different depths.

```smalltalk
gen := UmeGrammarSdGenGenerator from: JSONGrammar new.
```

---

## Corpus Heuristic Selection

When using `UmeCorpusWithMutationsGenerator`, you can choose how seeds are picked:
- **`UmePickBestElementDifferenceHeuristic`**: Favors seeds that are structurally different.
- **`UmeTournamentSelectorHeuristic`**: Runs a tournament between candidates.
- **`UmeRandomSelectorHeuristic`**: Pure random selection.

```smalltalk
generator heuristic: UmeTournamentSelectorHeuristic new.
```
