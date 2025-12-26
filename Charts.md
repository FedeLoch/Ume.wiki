# 📊 Performance Analysis & Charts

PBT provides built-in tools to visualize the progress of your fuzzer and identify performance outliers. It uses **Roassal** for in-Pharo live charts and a **Python integration** for advanced convergence analysis.

---

## 📈 Live Charts (Pharo)

The `PBTResult` object offers several methods to visualize your data without leaving the Pharo environment.

### 1. Execution Time Over Iterations
See how the fuzzer discovers increasingly complex or "heavy" inputs over time.
```smalltalk
result plotByExecutionTime open.
```
- **X-Axis**: Number of cases executed.
- **Y-Axis**: Time consumed by each case (typically in milliseconds).

### 2. Discovering Outliers
Automatically identifies anomalous cases using the **Interquartile Range (IQR)** method. This is perfect for finding "Performance Bugs" that deviate significantly from the average execution time.
```smalltalk
result plotOutliers open.
```

### 3. Custom Scoring
If you've defined a custom `score:` block in your `PBTSchema`, you can plot how the framework maximizes that score.
```smalltalk
result plotByScore open.
```

---

## 🌡 Advanced Analysis: Heatmap of Discoveries

For research or long-running fuzzing campaigns, PBT includes a Python script (`plot_pbt_results.py`) that aggregates multiple runs to visualize the **Discovery Heatmap**.

### Features:
- **Best Discovery Accumulation**: Plots the "best case found so far" for each iteration.
- **Run Variance (Fan Chart)**: Shows the distribution (mean and standard deviation) across multiple independent fuzzing sessions.
- **Logarithmic Scaling**: Helps visualize outliers that are orders of magnitude slower than the baseline (common in exponential complexity bugs).

---

## 💾 Data Export & Interoperability

You can export your results to standard formats for use with external data science tools (Python, R, Excel).

### CSV Export
```smalltalk
result exportAsCSV.
```
This generates a CSV file with columns for execution time, score, and case ID, saved in your local Pharo image directory.

### STON Serialization
Keep the full richness of your test cases (including the receiver and arguments) by serializing the entire result set.
```smalltalk
result writeToFile: 'campaign_2024.ston'.
```

---

## 🛠 Low-Cost API for Measurements

If you are building your own tools, you can access the raw performance data directly from a `PBTResult` or its `performanceResult` helper:

```smalltalk
perf := result performanceResult.
perf maxTime.     "Worst case latency"
perf averageTime. "Baseline latency"
perf worstCase.   "The actual PBTTest object for the slowest case"
```

---
*Tip: When analyzing charts, look for "staircase" patterns in execution time—these indicate the fuzzer successfully mutating a seed into a new, more expensive code path.*
