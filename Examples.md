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

property := [ :a :args :result | result = (a + args first) ].

schema := UmeSchema
    receiver: receiver
    method: SmallInteger >> #+
    arguments: argumentConstraints
    property: property.

runner := UmeRunner test: schema times: 10000.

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
property := [ :coll :args :res | 
    res isSorted & (res size = coll size) 
].

schema := UmeSchema new 
    receiverConstraint: receiver; 
    property: property;
    method: SequenceableCollection >> [#sort](https://github.com/FedeLoch/Ume/wiki/Examples/_edit#sort).

UmeRunner test: schema for: 42 seconds.

runner guidedByExecutionTime.

runner run
```

---

## Example 3: NeoJSON Performance Sanity

Testing `NeoJSONReader` with complex structural mutations to ensure parser stability.

```smalltalk
"Define the grammar-based mutator."
mutator := UmeGrammarLiteralsMutator from: JSONGrammar new.
mutator maxInputSize: 50.

"Corpus-based generator starts with a seed and evolves it."
generator := UmeCorpusGenerator new
		  seeds: { '{"n":true,"n":true,"x":6}' };
		  mutationsPerIteration: 100;
		  mutators: { mutator };
		  heuristic: UmePickBestElementDifferenceHeuristic new.

receiverConstraint := UmeObjectConstraint new
	generator: (UmeConstantGenerator new value: NeoJSONReader).
	
argumentConstraints := {
	UmeObjectConstraint new generator: generator
}.

schema := UmeSchema new 
	receiverConstraint: receiverConstraint;
	method: NeoJSONReader class >> #fromString:;
	argumentConstraints: argumentConstraints;
	property: [ :regex :input :result | true ];
	score: [ :re :inputs :res | 1 ].

runner := UmeRunner test: schema for: 2 minutes.
runner guidedByMethodsCalls. "Optimize discovery of complex path.s"
runner run.
```

---

## Example 4: Regression Testing with `UmeUnitTest`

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
