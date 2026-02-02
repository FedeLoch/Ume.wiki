# Getting Started

## Installation

Load Ume into Pharo:

```Smalltalk
Metacello new
    baseline: 'Ume';
    repository: 'github://FedeLoch/Ume:main';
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

receiver := UmeObjectConstraint new
    generator: (UmeGenerator oneOf: range).

argumentConstraints := {
    UmeObjectConstraint new generator: (UmeGenerator oneOf: range)
}.

assert := [ :n :args :result | args first + n = result ].

schema := UmeSchema new
    receiverConstraint: receiver;
    argumentConstraints: argumentConstraints;
    assert: assert.

UmeRunner test: SmallInteger >> #+ from: schema.
```

### Generating Tests

You can run by:

- Fixed number of tests
```Smalltalk
UmeRunner test: method from: schema times: 500.
```

- Fixed duration
```Smalltalk
UmeRunner test: method from: schema for: 3 seconds.
```

- Coverage tolerance
```Smalltalk
UmeRunner test: method from: schema withCoverageTolerance: 0.90.
```