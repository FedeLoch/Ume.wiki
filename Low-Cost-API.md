# ⚡ Low-Cost Instrumentation API

PBT is designed to be efficient. While deep instrumentation provides the most data, it can significantly slow down the fuzzing loop. The **Low-Cost API** allows you to balance visibility and performance by controlling the scope and overhead of the instrumentation.

---

## 🎯 The "Low-Cost" Philosophy

The goal of the low-cost API is to provide enough feedback for the fuzzer to explore the search space without paying the price of full system profiling. This is achieved through three main strategies:

1.  **Scope Restriction**: Only instrument what is necessary.
2.  **Explicit Exclusion**: Skip methods that are known to be stable or high-overhead.
3.  **Incremental Analysis**: Only process changes in state between iterations.

---

## 🛠 Using the API

### 1. Restricted Scope (`withLowCost`)
By default, some PBT configurations attempt to instrument all reachable methods. You can force PBT to only instrument the **target method** itself to minimize overhead.

```smalltalk
runner := PBTRunner test: MyClass >> #myDeepMethod from: schema.
runner withLowCost. "Only #myDeepMethod will be instrumented"
```

### 2. Excluding Methods (`<noInstrumentation>`)
If there are specific methods that you don't want the fuzzer to measure (e.g., logging, helper utilities, or performance-critical loops that would be ruined by hooks), you can add a pragma to them:

```smalltalk
MyClass >> helperMethod
    <noInstrumentation>
    ^ someComplexLogic
```
PBT will automatically skip these methods during the instrumentation phase.

### 3. Progressive Instrumentation Levels
`PBTRunner` provides different levels of reachability analysis to find methods to instrument:

- **Target Only** (`withLowCost`): Only the entry point.
- **Direct Calls**: Methods directly called by the target.
- **Package Scope**: All methods within the target's package.
- **Reachable methods**: A recursive search of all possible execution paths.

---

## 🧪 Measuring the Overhead

You can compare the impact of instrumentation using the `PBTResult` timings. If the fuzzing loop becomes too slow (low "cases per second"), consider switching to a lower-cost instrumentation mode.

```smalltalk
"Example: Comparing full package coverage vs low cost"
res1 := PBTRunner testWithPackageCoverage: target from: schema for: 1 minute.
res2 := PBTRunner test: target from: schema for: 1 minute. "Low cost by default"

Transcript show: 'Package cases: ', res1 tests size asString; cr.
Transcript show: 'Low-cost cases: ', res2 tests size asString; cr.
```

---

## 🧩 Advanced: Custom Evaluators

For total control, you can configure the `PBTEvaluator` with specific profilers:

```smalltalk
evaluator := PBTEvaluator new.
evaluator profilingByExecutionTime. "Very low overhead, only measures latency"

runner := PBTRunner new 
    evaluator: evaluator;
    ...
```

---
*Tip: Start with `withLowCost` for initial exploration and only expand the instrumentation scope if the fuzzer gets stuck or fails to find new coverage.*
