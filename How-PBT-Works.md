How PBT Works

PBT explores a space of generated inputs to find violations of properties, performance anomalies, or coverage gaps.

---

## Internal Workflow

1. Generate a receiver object based on its constraint  
2. Generate each argument  
3. Execute the target message  
4. Measure:
   - Result value
   - Coverage information
   - Execution time
   - Memory allocation
   - Custom score (if defined)
5. Apply guided search if enabled
6. Collect results in a `PBTResult`

---

## Schema Structure

- Receiver Constraint: Describes how to generate the receiver object.

- Argument Constraints: Array of constraint generators, one per argument.

- Assert Block: The Assertion block will be used to verify if a generated PBT case passes the properties.

```smalltalk
[:receiver :arguments :result | ... ]
```

## PBT Runner Feedback-Guided metric

Available strategies:
- guidedByCoverage
- guidedByExecutionTime
- guidedByAllocatedMemory
- guidedByScore
- guidedByMethodsCalled
- guidedByBytecodes

## Schema's Example

```Smalltalk
schema := PBTSchema new
    receiverConstraint: receiver;
    argumentConstraints: argumentConstraints;
    assert: assert;
```