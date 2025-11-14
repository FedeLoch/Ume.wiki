# Examples

Here are several runnable examples demonstrating PBT usage.

---

## Example 1 – Integer Addition

```smalltalk
receiver := PBTObjectConstraint new generator: (PBTGenerator oneOf: (1 to: 100)).

argumentConstraints := { PBTObjectConstraint new generator: (PBTGenerator oneOf: (1 to: 100)) }.

assert := [ :a :args :result | result = a + args first ].

schema := PBTSchema new
    receiverConstraint: receiver;
    argumentConstraints: argumentConstraints;
    assert: assert.

PBTRunner test: SmallInteger >> #+ from: schema times: 5000.
```

## Example 2 - Sorting a Collection

```Smalltalk
collGen := PBTObjectGenerator onceInstance: [ :instance :props |
    20 timesRepeat: [ instance add: (props at: 'item') gen ] ].

receiver := PBTObjectConstraint new
    objectClass: OrderedCollection;
    generator: collGen;
    props: { ('item' -> (PBTObjectConstraint new generator: (PBTGenerator oneOf: (1 to: 100)))) }.

assert := [ :coll :args :res | res = coll sort & (res size = coll size) ].

schema := PBTSchema new receiverConstraint: receiver; assert: assert.

PBTRunner test: OrderedCollection >> #sort from: schema for: 3 seconds.
```

## Example 3 – Regex Grammar Exploration

```Smalltalk
TODO
```