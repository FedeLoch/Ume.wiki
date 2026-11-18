# Ume bottlenecks

Found while running performance-fuzzing campaigns on Pharo libraries (Zinc, STON, the Smalltalk parser,
Regex-Core) with `UmeRunner`, guided by method calls. Each item gives the code it points at, what was measured, and
possible fixes, most impactful first.

**Versions** (the ones `hunt/pharo/image/base.image` was built with, by `hunt/pharo/setup.sh`):

| Repository | Commit | Paths below are relative to |
| --- | --- | --- |
| FedeLoch/Ume (local checkout, includes Coverage2) | `ff9e96c` (2026-10-20) | `~/Documents/GitHub/Ume` |
| FedeLoch/MethodProfiler | `4b80b8b` (2026-07-03) | `src/` of that repository |
| FedeLoch/PBA | `3f4d0bf` (2026-05-20) | the repository root |
| pharo-contributions/MethodProxies | `76768b3` (2026-05-18) | |

Image: Pharo 14.0 build 791 (42a90c7), VM v12.0.6-beta, macOS arm64. Times marked † were taken while three other
Pharo processes ran, so the absolute values run high; the shares hold.

## Summary

| # | Bottleneck | Where | Cost measured |
| --- | --- | --- | --- |
| 1 | Method proxies are installed and removed around every case | `MethodProfiler.class.st:29-43` | ~99% of each case's time |
| 2 | Coverage instrumentation is always on, and recompiles a method per link | `UmeRunner.class.st:469-472`, `C2CoverageCollector.class.st:154-171`, `:321-328` | 24 s per parser campaign, plus ~0.18 s per case |
| 3 | Every case runs twice | `UmeEvaluator.class.st:128-134`, `PBAnalyzer.class.st:28-32` | ×2 the target's own run |
| 4 | Up to 4,096 mutations per input by default | `UmeCorpusGenerator.class.st:110-112` | inputs drift far from the corpus |
| 5 | No per-case timeout | `UmeEvaluator.class.st:55` | one slow input stalls a campaign |
| 6 | An error discards the counts already taken | `UmeEvaluator.class.st:55-65`, `UmeMethodsCallsGuide.class.st:31-35` | error inputs can never guide |
| 7 | Per-case results hold every instrumented method, keyed by a new string | `MethodProfiler.class.st:10-14`, `PBAnalyzer.class.st:121-122`, `UmeFeedbackEvaluator.class.st:52-62` | O(instrumented methods) per case |
| 8 | The default scope can come out almost empty | `UmeRunner.class.st:514-524` | 1 method instead of 89 |

---

## 1. Method proxies are installed and removed around every case

**Where:** FedeLoch/MethodProfiler, `src/MethodProfiler/MethodProfiler.class.st:29-43`
(`MethodProfiler class >> profile:for:`), called for every case by PBA's `PBAMethodProfiler.class.st:19`, which
`UmeEvaluator.class.st:55` reaches through `analyzer analyze: case`.

```smalltalk
methodProxies := methods collect: [ :method |
	MpMethodProxy onMethod: method handler: (MethodHandler new method: method) ].   "29-31"
...
[ methodProxies do: #install.                                                    "37"
  MpMethodProxy enableInstrumentation.
  block value ]
	ensure: [ MpMethodProxy disableInstrumentation.
		methodProxies do: [ :mp | mp isInstalled ifTrue: [ mp uninstall ] ] ]           "42"
```

**Measured** (per case, average of 10†):

| Target | Methods instrumented | The run itself | Run under proxies | Install | Uninstall | `profile:for:` in all |
| --- | --- | --- | --- | --- | --- | --- |
| `STON fromString:` | 250 | 0.2 ms | 0.6 ms | 26 ms | 25 ms | 50 ms |
| Smalltalk parser + formatter | 1,504 | 0.2 ms | 3.4 ms | 129 ms | 136 ms | 281 ms |

About 99% of a case is installing and removing proxies, and the cost grows with the scope: instrumenting more
methods, which is what makes method-call guidance useful, is exactly what makes it slow.

**Possible fixes**

1. **Install once per campaign.** Give `MethodProfiler` an instance that installs its proxies in `install`, removes
   them in `uninstall`, and offers `resetCounts` and `counts`. `PBAMethodProfiler` keeps one such instance, and
   `UmeRunner>>runCampaign:` wraps its loop in install/uninstall, as it already does for coverage with
   `collector runOn:`. Per case, only `resetCounts`, then `MpMethodProxy enableInstrumentation` and
   `disableInstrumentation` around the run (the global switch already exists). Expected: STON from ~50 ms to
   ~1 ms per case.
2. **Cheaper counters.** One `Array` of counts indexed by method position instead of one `MethodHandler` object
   per method; `beforeExecutionWithReceiver:arguments:` becomes `counts at: index put: (counts at: index) + 1`.
3. If proxies must stay per case, **cache the proxy objects** across cases (only `install`/`uninstall` repeat), and
   install the ones whose methods the previous cases actually reached.

## 2. Coverage instrumentation is always on, and recompiles a method per link

**Where:**

- `Ume/UmeRunner.class.st:469-472`, `runCampaign:` always builds a `C2CoverageCollector` over every instrumented
  method and runs the whole campaign inside `collector runOn:`, whatever the guide is;
- `Coverage2/C2CoverageCollector.class.st:154-171`, `install`: one `MetaLink` per sequence node, each with
  `optionCompileOnLinkInstallation: true`;
- `Coverage2/C2CoverageCollector.class.st:321-328`, `uninstall`: `links do: #uninstall`;
- per case, `Ume/UmeEvaluator.class.st:46` (`collector resetResult`) and `:57` (`collector collectResult`, which runs
  `remapMethods` and `C2IncrementalResult>>collectResult:` in `C2CoverageCollector.class.st:117-124`).

**Measured** (profile of a 3-case campaign on the parser, 1,560 methods instrumented; Pharo 13.1 with Ume
`698657e`, whose Coverage2 differs from `ff9e96c` by one line):

| Step | Time | Share of the campaign |
| --- | --- | --- |
| `C2CoverageCollector>>install` (`OCProgramNode>>link:` → `ReflectiveMethod>>compileAndInstallCompiledMethod`) | 12.6 s | 38% |
| `C2CoverageCollector>>uninstall` (`MetaLink>>uninstall` → `compileAndInstallCompiledMethod`) | 11.7 s | 36% |
| the three cases (`genTest:with:`), of which `collectResult` | 1.3 s, of which 0.53 s | 4% |

Two side effects: coverage hooks (`tagExecuted:inMethod:`) also fire during the run that `PBACallBacksProfiler`
times, so measured execution times include coverage overhead; and a campaign of a few minutes on a large scope
spends a large share of its budget installing and removing links.

**Possible fixes**

1. **Collect coverage only when something uses it**: `guidedByCoverage`, `UmeStopCoverageCriteria`
   (`withCoverageTolerance:`), or an explicit `runner collectCoverage`. Otherwise `runCampaign:` runs the loop
   directly and passes a null collector.
2. **Recompile each method once.** Group the sequence nodes by method, attach all of a method's links, then compile
   it once (for example, install with `optionCompileOnLinkInstallation: false` and recompile each method explicitly at
   the end); do the same on uninstall. The profile shows one `compileAndInstallCompiledMethod` per link.
3. **Keep coverage out of the timed run**: disable the hooks (a flag checked first in `tagExecuted:inMethod:`) while
   `PBACallBacksProfiler` runs the case.
4. **Make `collectResult` incremental**: avoid `remapMethods` per case when the methods haven't changed.

## 3. Every case runs twice

**Where:** `Ume/UmeEvaluator.class.st:128-134`:

```smalltalk
profilingByMethodCalls
	analyzer profilers: { self executionTimeProfiler. PBAMethodProfiler new }
```

and PBA's `PBA/PBAnalyzer.class.st:28-32`, where `analyze:` runs the program once per profiler
(`PBACallBacksProfiler.class.st:14` and `PBAMethodProfiler.class.st:19`).

**Measured:** the target runs twice per case, once timed and once counted. For a cheap target this is hidden by
item 1. Once item 1 is fixed, it is a ×2 on the target's own cost, and for slow inputs (the interesting ones) it
doubles the wall time of exactly the cases that matter.

**Possible fixes**

1. When guided by method calls, **count only**: drop the time profiler from `profilingByMethodCalls`, and time a case
   only when it becomes a top case (a lazy re-run, which also gives a cleaner, uninstrumented measurement).
2. Or **time the counted run** and mark it as instrumented time, which is enough for ranking within a campaign.

## 4. Up to 4,096 mutations per input by default

**Where:** `Ume/UmeCorpusGenerator.class.st:110-112`:

```smalltalk
m := (2 to: 12) atRandom.
times := mutationsPerIteration ifNil: [ (2 ** m) ] ifNotNil: [ mutationsPerIteration ].
```

**Measured:** with the default, a 30-second campaign on `ZnMimeType fromString:` (Pharo 13.1, Ume `698657e`) kept
252 cases, 251 of them errors, and the one valid record was `'iept/tnxal'`: the letters of the seed `'text/plain'`
shuffled. With `mutationsPerIteration: 3` (the value *Ume in 10 Minutes* uses) it still kept mostly errors (196 of
198), because `ZnMimeType` is strict about its format; so on this target the measured gain is small, and most of the
loss comes from item 6. The point stands for any structured input: a stack of 2^m mutations with m up to 12 rewrites
an input of a few dozen characters many times over, so the search stops being local to the corpus.

**Possible fixes**

1. **A smaller default range**: AFL's havoc stacks 2^(1..7) = 2 to 128 mutations, and most of the time far fewer;
   something like `2 ** (0 to: 4) atRandom` (1 to 16) keeps inputs close to the corpus.
2. **Scale with the input**: at most a fraction of the input's size (for example `(input size // 8) max: 1`), so short
   inputs aren't rewritten completely.
3. **Make it adaptive**: let the mutator scheduler also learn the stack size (MOPT does it for operators; the same
   reward can drive the count).

## 5. No per-case timeout

**Where:** `Ume/UmeEvaluator.class.st:55`, `profilingResult := analyzer analyze: case`: nothing bounds the run.

**Measured:** a single backtracking regex input (`^(a+)+$` with a long subject) runs for hours, and with it the
whole campaign (and `UmeTimeCriteria` is only checked between cases). Our campaigns work around it by wrapping each
target in `valueWithin: 2 seconds onTimeout: [ ... signal ]`.

**Possible fixes**

1. **A timeout per case** in the evaluator (`UmeRunner>>caseTimeout:`, default a few seconds), applied to the block
   given to `PBAProgram from:` at `UmeEvaluator.class.st:50-51`, so every profiler's run is bounded.
2. **Record it as an outcome** (`UmeEvalTimeout`): for performance fuzzing a timeout is the best possible finding, so
   it should become a top case and an outlier, not an error.

## 6. An error discards the counts already taken

**Where:** `Ume/UmeEvaluator.class.st:55-65`. When the target signals an error, it unwinds out of
`analyzer analyze: case` (line 55), so `profilingResult` is never assigned, and the handler at line 60 builds an
`UmeEvalError` with `profilingResult: nil`. `Ume/UmeMethodsCallsGuide.class.st:31-35` then answers an empty
`Dictionary`, so the case can never improve a record. The counts did exist: `MethodProfiler>>profile:for:` still
uninstalls in its `ensure:` (line 40), but its result is lost.

**Measured:** of 353 cases kept in a 30-second STON campaign (Pharo 14, Ume `ff9e96c`), 345 were errors with no
counts. STON's costliest
path is an error path: an unknown class name makes it scan every class in the image (about 170,000 calls for six
characters), and method-call guidance can't see it.

**Possible fixes**

1. **Catch inside the program**: `PBAProgram>>run` (PBA, `PBA/PBAProgram.class.st:71-74`) evaluates the block with
   `on: Error do:` and keeps the error; every profiler then completes, and the evaluator raises or records the error
   afterwards with the full profile.
2. **Rank errors apart**: keep a separate best-value table for error cases (`UmeFeedbackEvaluator`), so a costly error
   path can become a top case without competing with valid inputs.

## 7. Per-case results hold every instrumented method, keyed by a new string

**Where:**

- FedeLoch/MethodProfiler `MethodProfiler.class.st:10-14`: `methodsCalled:` builds a `Dictionary` with one entry per
  handler, keyed by `handler method name` (a new string such as `'STONReader>>#parseValue'`), including methods that
  weren't called;
- PBA `PBA/PBAnalyzer.class.st:121-122`: `logIntermediateResult:` copies and flattens the results (summing
  `methodsCalled`) on every case, before checking whether there is a `logStream` at all;
- `Ume/UmeMethodsCallsGuide.class.st:31-35` and `Ume/UmeFeedbackEvaluator.class.st:52-62` then walk every key.

**Measured:** not measured on its own; it is O(instrumented methods) of string building, dictionary inserts and
lookups per case (1,500 entries per case on the parser), even when the input reached ten methods.

**Possible fixes**

1. **Report only the methods called** (`count > 0`), keyed by the `CompiledMethod` itself (identity), not by its name.
2. In `logIntermediateResult:`, **return early when `logStream` is nil**.
3. Keep the per-method best buckets in an `Array` indexed like the counters of item 1.2.

## 8. The default scope can come out almost empty

**Where:** `Ume/UmeRunner.class.st:514-524`, `target:`:

```smalltalk
methodsToInstrument := (self isKernelMethod: targetMethod)
	ifTrue: [ target selfReachableMethods ] ifFalse: [ target sendReachableMethods ]
```

**Measured:** for a target method that calls the library inside a block
(`^ [ ZnMimeType fromString: aString ] valueWithin: 2 seconds onTimeout: [ ... ]`), `sendReachableMethods` gave
**1** method (the target itself); for `ZnMimeType class >> #fromString:` directly, it gives 89. With one method
instrumented, method-call guidance has nothing to work with, silently.

**Possible fixes**

1. **Entry points**: `runner instrumentFrom: { ZnMimeType class >> #fromString: }`, which takes the
   `sendReachableMethods` of the given methods; our campaigns do this by hand with `methodsToInstrument:`.
2. **Follow sends inside blocks** when computing reachability, if that's what stops it here.
3. **Warn when the scope is tiny** (for example fewer than 5 methods) at the start of `run`.

---

## Not Ume, but worth knowing

- **An image saved while a forked experiment runs carries it.** A copy of an image saved in the middle of a
  `MatePaperExperiment` run resumed that process on every start and took about 40% of the CPU during campaigns: STON
  ran 251 inputs in 30 s with it, 1,780 without. Campaign images should be built by a script (`hunt/pharo/setup.sh`)
  or checked for user processes before a run.
- **Throughput, for scale:** with items 1 to 4 as they are, a 30-second campaign ran 539 STON inputs (18 per second)
  and 1,223 regex inputs on Pharo 14†. A plain MetaLink counter installed once per campaign (our `scripts/hunt.st`)
  ran about 310 STON inputs per second and about 30,000 `ZnMimeType` inputs per second on Pharo 13.1. Fixing item 1
  should close most of that gap.
