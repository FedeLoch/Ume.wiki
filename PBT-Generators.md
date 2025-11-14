Generators produce objects for receiver or argument constraints.

## Built-in Generators

- `PBTConstantGenerator`: Always returns the same value.

- `PBTOptionsGenerator`: Chooses randomly among fixed options.

- `PBTGenericGenerator`: Uses a block to produce each new value.

- `PBTObjectGenerator`: Creates structured objects (using props).

- `PBTGrammarGenerator`: Produces valid strings from a grammar.

- `PBTPointGenerator`: Creates random points.

- `PBTHillClimbingGenerator`: Feedback-guided mutation from previous best input.

- `PBTCorpusWithMutationsGenerator`: The state-of-the-art generator, it uses a corpus of cases based guided by a metric and a list of input mutators to generate a new interesting input.

## Example: Corpus Generator

```Smalltalk
PBTCorpusWithMutationsGenerator new
		  seedGenerator: (PBTConstantGenerator new value: seed);
		  mutationsPerIteration: mpi;
		  mutators: mutators;
		  heuristic: PBTPickBestElementDifferenceHeuristic new
```