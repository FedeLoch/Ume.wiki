Ume explores a space of generated inputs to find violations of properties, performance anomalies, or coverage gaps.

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
6. Collect results in a `UmeResult`

## Schema Structure

- Receiver Constraint: Describes how to generate the receiver object.

- Argument Constraints: Array of constraint generators, one per argument.

- Method: The method to test. 

- Property : The Property will be used to verify if a generated Ume case passes the properties.
A property can be a block:
```smalltalk
[:receiver :arguments :result | ... ]
```
or a UmeProperty object. 

## Ume Runner Feedback-Guided metric

TODO

## Schema's Example

```Smalltalk
schema := UmeSchema new
    receiverConstraint: receiver;
    argumentConstraints: argumentConstraints;
    assert: assert;
    method: method.
```
You can also use a static definition: 
```Smalltalk
schema := UmeSchema
    receiver: receiver;
    method: method
    argument: argumentConstraints;
    property: property;
```
