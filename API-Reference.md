This page documents the main public API of PBT.


# PBTRunner

- test:from:`: Runs with default configuration.

- `test:from:times:`: Runs a fixed number of test cases.

- `test:from:for:`: Runs for a fixed duration.

- `test:from:withCoverageTolerance:`: Stops when coverage reaches tolerance.

# PBTSchema

- `receiverConstraint:`: Sets receiver constraint.

- `argumentConstraints:`: Sets argument constraints.

- `assert:`: Sets the assert block.

# PBTResult

Provides:

- `tests`
- `successfulTests`
- `failingTests`
- `errorTests`
- `topCases` tests
- Coverage metrics
- Performance metrics
- Execution time distribution
- Custom score distribution

See: **[[Examples]]**