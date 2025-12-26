# 🧪 PBT Generators

Generators are the heart of PBT. They define how test cases are created and how the framework "learns" from previous executions to explore the most interesting parts of the input space.

---

## 🏗 Base Class: `PBTGenerator`

All generators inherit from `PBTGenerator`. The two core methods every generator must implement (or inherit) are:
- `gen: aConstraint`: Produces a new value.
- `feed: aFeedback`: (Optional) Processes feedback from a test execution to adjust future generation.

---

## 📦 Core Generators

### 1. `PBTConstantGenerator`
The simplest generator. It always returns the same value.
- **Usage**: Useful for fixed parameters or baseline seeds.
- **Factory**: `PBTGenerator always: aValue`

```smalltalk
gen := PBTGenerator always: 42.
```

### 2. `PBTOptionsGenerator`
Picks a random value from a provided collection (Range, Array, etc.).
- **Strategy**: Pure random selection.
- **Factory**: `PBTGenerator oneOf: #(1 2 3)` or `PBTGenerator oneOf: (1 to: 100)`

```smalltalk
gen := PBTGenerator oneOf: #(true false nil).
```

### 3. `PBTPointGenerator`
A specialized generator for `Point` objects.
- **Default**: Generates points in the range `(-100@ -100)` to `(100@100)`.
- **Customization**: Can fix X or Y coordinates.

```smalltalk
gen := PBTPointGenerator new.
gen fixedX: 10. "All generated points will have x=10"
```

### 4. `PBTGenericGenerator`
Delegates generation and feedback handling to user-defined blocks.
- **Factory**: `PBTGenerator do: [ :props :feedback | ... ]`

```smalltalk
gen := PBTGenerator do: [ :props :feedback | 100 atRandom ].
```

---

## 🏛 Object Generators

### 1. `PBTObjectGenerator`
Designed to instantiate and populate Pharo objects.
- **Logic**: Takes a class and a "then" block. It instantiates the class and lets the block configure the instance using values from sub-generators (via `props`).
- **Factory**: `PBTGenerator onceInstance: [ :inst :props | ... ] of: MyClass`

```smalltalk
gen := PBTGenerator onceInstance: [ :instance :props |
    instance 
        setPoint: (props at: 'origin') gen 
        point: (props at: 'corner') gen.
    instance 
] of: Rectangle.
```

### 2. `PBTObjectGrammarGenerator`
A hybrid that uses a grammar to define the structure of an object. It generates a derivation tree and then maps it back to a Pharo object using `asPharoObject`.

```smalltalk
gen := PBTObjectGrammarGenerator from: JSONGrammar new.
```

---

## 📈 Search & Feedback Generators

### 1. `PBTHillClimbingGenerator`
Implements a basic local search.
- **Mechanics**: It starts with a base case. For each iteration, it applies a mutation. If the feedback is positive (e.g., better coverage or performance), it keeps the mutation as the new base; otherwise, it reverts.
- **Factory**: `PBTGenerator base: [ ... ] mutating: [ :current | ... ]`

```smalltalk
gen := PBTGenerator 
    base: [ 'seed' ] 
    mutating: [ :value :constraint :feedback |
        value copyWith: $! 
    ].
```

### 2. `PBTDyncamicSelectionGenerator`
An ensemble generator that balances multiple sub-generators.
- **Automatic Weighting**: It tracks the success rate of each sub-generator. Successful generators get their weight increased, increasing their probability of being chosen in future iterations.
- **Formula**: $P(x) = \frac{\text{weight}(x)}{\sum \text{weights}}$

```smalltalk
gen := PBTDyncamicSelectionGenerator new 
    generators: { 
        PBTGenerator always: true. 
        PBTGenerator always: false 
    }.
```

### 3. `PBTCorpusWithMutationsGenerator`
The primary engine for AFL-style fuzzer exploration.
- **Corpus**: Maintains an evolving collection of "interesting" inputs (those that improved coverage or score).
- **Heuristic**: Uses a selection heuristic (like Tournament Selection or Random) to pick a seed from the corpus.
- **Mutation Loop**: Applies multiple rounds of mutations (defined by `mutationsPerIteration`) to the chosen seed.

```smalltalk
gen := PBTCorpusWithMutationsGenerator new
    seedGenerator: (PBTGenerator always: '{"a":1}');
    mutators: { PBTByteFlipMutator new };
    mutationsPerIteration: 5.
```

---

## 🌳 Grammar-Based Generators

Grammar generators produce strings that strictly follow a BNF-style grammar.

### 1. `PBTGrammarGenerator`
Standard grammar generation (Random Derivations).
- **Feedback**: It tracks which grammar rules lead to successful cases and adjusts the internal "weight" of those productions.

```smalltalk
gen := PBTGrammarGenerator new grammar: JSONGrammar new.
```

### 2. `PBTGrammarMCTSGenerator` (Advanced)
Uses **Monte Carlo Tree Search** to explore the grammar.
- **Upper Confidence Bound (UCB)**: Balances exploration and exploitation.
- **Backpropagation**: After each test, it propagates the reward up the AST.

```smalltalk
gen := PBTGrammarMCTSGenerator from: JSONGrammar new.
```

### 3. `PBTGrammarGramatronGenerator`
Inspired by the Gramatron fuzzer. It uses an automaton-based approach to generate strings.

```smalltalk
gen := PBTGrammarGramatronGenerator from: JSONGrammar new.
```

### 4. `PBTGrammarSdGenGenerator`
Focuses on "Stochastic Derivation" using weighted production rules at different depths.

```smalltalk
gen := PBTGrammarSdGenGenerator from: JSONGrammar new.
```

---

## 🔧 Selection Heuristics (for Corpus)

When using `PBTCorpusWithMutationsGenerator`, you can choose how seeds are picked:
- **`PBTPickBestElementDifferenceHeuristic`**: Favors seeds that are structurally different.
- **`PBTTournamentSelectorHeuristic`**: Runs a tournament between candidates.
- **`PBTRandomSelectorHeuristic`**: Pure random selection.

```smalltalk
generator heuristic: PBTTournamentSelectorHeuristic new.
```
