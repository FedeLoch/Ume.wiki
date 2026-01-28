# Getting Started

## Installation

Load Ume into Pharo:

```Smalltalk
Metacello new
    baseline: 'PBT';
    repository: 'github://FedeLoch/PBT:main';
    onConflictUseIncoming;
    load.
```

## Basic Concepts

A Ume test requires:
- A receiver constraint (how to generate the object that receives the message)
- A list of argument constraints
- An assert block checking the property
- A schema combining the above

## Minimal Example

```Smalltalk
range := SmallInteger minVal to: SmallInteger maxVal.

receiver := PBTObjectConstraint new
    generator: (PBTGenerator oneOf: range).

argumentConstraints := {
    PBTObjectConstraint new generator: (PBTGenerator oneOf: range)
}.

assert := [ :n :args :result | args first + n = result ].

schema := PBTSchema new
    receiverConstraint: receiver;
    argumentConstraints: argumentConstraints;
    assert: assert.

PBTRunner test: SmallInteger >> #+ from: schema.
```

### Generating Tests

You can run by:

- Fixed number of tests
```Smalltalk
PBTRunner test: method from: schema times: 500.
```

- Fixed duration
```Smalltalk
PBTRunner test: method from: schema for: 3 seconds.
```

- Coverage tolerance
```Smalltalk
PBTRunner test: method from: schema withCoverageTolerance: 0.90.
```