# The Feedback System

Ume is a "Guided Fuzzer." This means it doesn't just generate random inputs; it observes the execution of each test case and uses that information to decide which inputs are "interesting" and should be used as parents for future mutations.

---

## 🏗 Architecture of Feedback

The system is centered around the **`PBTFeedbackEvaluator`**, which acts as a global scoreboard for the fuzzing campaign.

### 🧩 Core Components:
- **`PBTFeedbackEvaluator`**: Manages multiple global tables (Scoreboards) and decides if a new case is a "Discovery."
- **`PBTFeedbackGuide`**: A strategy object that defines **what** we are looking at (Coverage, Latency, Memory, etc.).
- **`PBTCaseFeedback`**: A small object returned after each execution, indicating the "Improvement" score.

---

## 📊 The Table System

The fuzzer maintains internal **Scoreboards** (Dictionaries) for different metrics. When a test case runs, the evaluator checks if it "conquered" any key in the table.

### 1. How a "Discovery" is Triggered
1.  A test case $C$ is executed.
2.  The `PBTEvaluator` captures raw metrics (e.g., $C$ called method `Array>>#add:` 50 times).
3.  The `FeedbackEvaluator` categorizes this value (usually using a logarithmic scale to avoid over-sensitivity).
4.  It checks the **Global Table**: "What is the maximum number of calls to `Array>>#add:` seen so far?"
5.  If $C$'s value is **higher** than the global record, $C$ is marked as an **Improvement** and added to the **Top Cases** (Corpus).

---

## 🛠 Available Feedback Guides (Tables)

You can change what the fuzzer "cares about" by switching the guide. This is usually done via the `PBTRunner` high-level API.

| Guide (Guide Class) | Logic | When to use |
| :--- | :--- | :--- |
| **Methods Called** (`PBTMethodsCallsGuide`) | Tracks the invocation count of every method in the target scope. | General purpose fuzzing. |
| **Coverage** (`PBTCoverageGuide`) | Tracks which Basic Blocks or Methods were reached. | Finding new code paths/branches. |
| **Execution Time** (`PBTExecutionTimeGuide`) | Tracks the latency of cases. | **Perfuzzing**: Finding exponential complexity or DOS vulnerabilities. |
| **Allocated Memory** (`PBTMemoryGuide`) | Tracks GC impact/object allocation. | Finding memory leaks or high-allocation bottlenecks. |
| **Score** (`PBTScoreGuide`) | Tracks the custom `score:` block result from your `PBTSchema`. | Maximizing a specific domain metric. |

---

## 📈 Value Categorization

To prevent the fuzzer from being overwhelmed by tiny fluctuations (e.g., a case taking 101ms instead of 100ms), values are often passed through a `category:` method:

```smalltalk
PBTFeedbackEvaluator >> category: value [
    value == 0 ifTrue: [ ^ 0 ].
    ^ value ln rounded
]
```
By using `ln rounded`, we group values into buckets. This ensures that the fuzzer only treats "order of magnitude" improvements as significant discoveries.

---

## 🚀 Configuring Feedback in your Runner

You can easily switch guides using the high-level API:

```smalltalk
runner := PBTRunner test: ... from: ...

"Default: Guided by Method Calls"
runner guidedByMethodsCalls. 

"Focus on discovering new code paths"
runner guidedByCoverage. 

"Focus on finding the slowest inputs"
runner guidedByExecutionTime. 
```

---
*Tip: The Feedback System is what enables **Automatic Regression Testing**. Only cases that trigger a 'Discovery' (Improvement > 0) are saved in the result set for later analysis.*
