# Examples

This document provides a collection of examples to help you understand how to use Ume in different scenarios, from simple properties to advanced performance fuzzing.

---

## Example 1: Integer Addition

The baseline for property-based testing. We check that adding two integers is commutative and correct.

```smalltalk
receiver := UmeObjectConstraint new 
    generator: (UmeGenerator oneOf: (SmallInteger minVal to: SmallInteger maxVal)).

argumentConstraints := { 
    UmeObjectConstraint new generator: (UmeGenerator oneOf: (SmallInteger minVal to: SmallInteger maxVal)) 
}.

assert := [ :a :args :result | result = (a + args first) ].

schema := UmeSchema new
    receiverConstraint: receiver;
    argumentConstraints: argumentConstraints;
    assert: assert.

runner := UmeRunner test: SmallInteger >> #+ from: schema times: 10000.

runner guidedByExecutionTime.

runner run
```

---

## Example 2: Sorting a Collection

Demonstrates how to generate complex objects (an `OrderedCollection`) and populate them with items.

```smalltalk
collGen := UmeGenerator onceInstance: [ :instance :props |
	(Random new nextIntegerBetween: 1 and: 100) timesRepeat: [
		instance add: (props at: 'item') gen
	] . instance ] of: OrderedCollection.

receiver := UmeObjectConstraint new
    objectClass: OrderedCollection;
    generator: collGen;
    props: { 
        'item' -> (UmeObjectConstraint new generator: (UmeGenerator oneOf: (1 to: 100))) 
    }.

"Property: Result is sorted, and size remains the same"
assert := [ :coll :args :res | 
    res isSorted & (res size = coll size) 
].

schema := UmeSchema new 
    receiverConstraint: receiver; 
    assert: assert.

UmeRunner test: SequenceableCollection >> #sort from: schema for: 42 seconds.

runner guidedByExecutionTime.

runner run
```

---

## Example 3: Regex Grammar Exploration

Uses `UmeTreeGrammarMutator` and `UmeCorpusWithMutationsGenerator` to find structurally valid regexes that might cause catastrophic backtracking or high execution time.

```smalltalk
"Define the grammar-based mutator."
mutator := UmeTreeGrammarMutator from: GncRegexGrammar new.
mutator maxInputSize: 50.

"Corpus-based generator starts with a seed and evolves it."
generator := UmeCorpusWithMutationsGenerator new
    seedGenerator: (UmeGenerator always: 'a*b+');
    mutators: { mutator };
    mutationsPerIteration: 3.

receiverConstraint := UmeObjectConstraint new 
    generator: generator;
    unwrap: [ :case | case asString ].

schema := UmeSchema new 
    receiverConstraint: receiverConstraint;
    assert: [ :rx :args :res | true ]. "Exploring performance, not correctness."

runner := UmeRunner test: RxMatcher >> #matches: from: schema for: 5 minutes.
runner guidedByMethodsCalls. "Optimize discovery of complex path.s"
result := runner run.
```

---

## Example 4: NeoJSON Performance Sanity

Testing `NeoJSONReader` with complex structural mutations to ensure parser stability.

```smalltalk
mutator := UmeTreeGrammarMutator from: JSONGrammar new.

generator := UmeCorpusWithMutationsGenerator new
    seedGenerator: (UmeGenerator always: '{"key": [1,2,3]}');
    mutators: { mutator };
    mutationsPerIteration: 5.

schema := UmeSchema new
    receiverConstraint: (UmeObjectConstraint new generator: (UmeGenerator always: NeoJSONReader));
    argumentConstraints: { UmeObjectConstraint new generator: generator };
    assert: [ :reader :args :res | 
        "Round-trip check"
        (NeoJSONWriter toString: res) = args first 
    ].

runner := UmeRunner test: NeoJSONReader class >> #fromString: from: schema for: 2 minutes.
runner guidedByBytecodes.
runner run.
```

---

## Example 5: Regression Testing with `UmeUnitTest`

Ume can automatically install discovered "top cases" as standard Pharo unit tests.

1.  **Inherit** from `UmeUnitTest`.
2.  **Define** your generators and target.
3.  **Run** `generateTests`.

```smalltalk
UmeUnitTest subclass: #MyParserTest
    ...

MyParserTest >> targetMethod [ ^ MyParser >> #parse: ]

MyParserTest >> generateTests [
    <script: 'self new generateTests'>
    super generateTests: 10 minutes
]
```
After the run, Ume will add methods like `test_12345` with the problematic inputs to your class, which you can then commit to your repository.
