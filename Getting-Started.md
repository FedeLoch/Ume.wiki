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
- The method to test

## Minimal Example

```Smalltalk
range := SmallInteger minVal to: SmallInteger maxVal.

receiver := UmeObjectConstraint new
    generator: (UmeGenerator oneOf: range).

argumentConstraints := {
    UmeObjectConstraint new generator: (UmeGenerator oneOf: range)
}.

property := [ :n :args :result | args first + n = result ].

schema := UmeSchema new
    receiverConstraint: receiver;
    argumentConstraints: argumentConstraints;
    property: property;
    method: SmallInteger >> #+.

runner:= UmeRunner test: schema.

runner run.
```

### Generating Tests

You can run by:

- Fixed number of tests
```Smalltalk
runner := UmeRunner test: schema times: 500.
runner run.
```

- Fixed duration
```Smalltalk
runner := UmeRunner test: schema for: 3 seconds.
runner run.
```

- Coverage tolerance
```Smalltalk
runner := UmeRunner test: schema withCoverageTolerance: 0.90.
runner run.
```