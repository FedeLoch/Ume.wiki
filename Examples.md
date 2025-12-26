# 🚀 Examples

This document provides a collection of examples to help you understand how to use PBT in different scenarios, from simple properties to advanced performance fuzzing.

---

## Example 1: Integer Addition

The baseline for property-based testing. We check that adding two integers is commutative and correct.

```smalltalk
receiver := PBTObjectConstraint new 
    generator: (PBTGenerator oneOf: (1 to: 100)).

argumentConstraints := { 
    PBTObjectConstraint new generator: (PBTGenerator oneOf: (1 to: 100)) 
}.

assert := [ :a :args :result | result = (a + args first) ].

schema := PBTSchema new
    receiverConstraint: receiver;
    argumentConstraints: argumentConstraints;
    assert: assert.

PBTRunner test: SmallInteger >> #+ from: schema times: 5000.
```

---

## Example 2: Sorting a Collection

Demonstrates how to generate complex objects (an `OrderedCollection`) and populate them with items.

```smalltalk
collGen := PBTObjectGenerator onceInstance: [ :instance :props |
    20 timesRepeat: [ instance add: (props at: 'item') gen ].
    instance 
] of: OrderedCollection.

receiver := PBTObjectConstraint new
    objectClass: OrderedCollection;
    generator: collGen;
    props: { 
        'item' -> (PBTObjectConstraint new generator: (PBTGenerator oneOf: (1 to: 100))) 
    }.

"Property: Result is sorted and size remains the same"
assert := [ :coll :args :res | 
    res isSorted & (res size = coll size) 
].

schema := PBTSchema new 
    receiverConstraint: receiver; 
    assert: assert.

PBTRunner test: OrderedCollection >> #sort from: schema for: 3 seconds.
```

---

## Example 3: Regex Grammar Exploration

Uses `PBTTreeGrammarMutator` and `PBTCorpusWithMutationsGenerator` to find structurally valid regexes that might cause catastrophic backtracking or high execution time.

```smalltalk
"Define the grammar-based mutator"
mutator := PBTTreeGrammarMutator from: GncRegexGrammar new.
mutator maxInputSize: 50.

"Corpus-based generator starts with a seed and evolves it"
generator := PBTCorpusWithMutationsGenerator new
    seedGenerator: (PBTGenerator always: 'a*b+');
    mutators: { mutator };
    mutationsPerIteration: 3.

receiverConstraint := PBTObjectConstraint new 
    generator: generator;
    unwrap: [ :case | case asString ].

schema := PBTSchema new 
    receiverConstraint: receiverConstraint;
    assert: [ :rx :args :res | true ]. "Exploring performance, not correctness"

runner := PBTRunner test: RxMatcher >> #matches: from: schema for: 5 minutes.
runner guidedByMethodsCalls. "Optimize discovery of complex paths"
result := runner run.
```

---

## Example 4: NeoJSON Performance Sanity

Testing `NeoJSONReader` with complex structural mutations to ensure parser stability.

```smalltalk
mutator := PBTTreeGrammarMutator from: JSONGrammar new.

generator := PBTCorpusWithMutationsGenerator new
    seedGenerator: (PBTGenerator always: '{"key": [1,2,3]}');
    mutators: { mutator };
    mutationsPerIteration: 5.

schema := PBTSchema new
    receiverConstraint: (PBTObjectConstraint new generator: (PBTGenerator always: NeoJSONReader));
    argumentConstraints: { PBTObjectConstraint new generator: generator };
    assert: [ :reader :args :res | 
        "Round-trip check"
        (NeoJSONWriter toString: res) = args first 
    ].

runner := PBTRunner test: NeoJSONReader class >> #fromString: from: schema for: 2 minutes.
runner guidedByBytecodes.
runner run.
```

---

## Example 5: Regression Testing with `PBTUnitTest`

PBT can automatically install discovered "top cases" as standard Pharo unit tests.

1.  **Inherit** from `PBTUnitTest`.
2.  **Define** your generators and target.
3.  **Run** `generateTests`.

```smalltalk
PBTUnitTest subclass: #MyParserTest
    ...

MyParserTest >> targetMethod [ ^ MyParser >> #parse: ]

MyParserTest >> generateTests [
    <script: 'self new generateTests'>
    super generateTests: 10 minutes
]
```
After the run, PBT will add methods like `test_12345` with the problematic inputs to your class, which you can then commit to your repository.
