# Strategy Scoring Rubrics

## Layer A: Objective Verification

Programmatic metrics computed from the data. Each has a value, threshold, and PASS/FAIL status.

### Metrics

| Metric | How to compute | Threshold | Tag if below |
|--------|---------------|-----------|-------------|
| `cross_source_validation` | Count cited themes that have signals from 2+ different source types. Divide by total cited themes. | 0.70 | FAIL |
| `source_coverage` | Count how many of the 9 source types contributed at least 1 cited theme. Divide by 9. | 0.60 | FAIL |
| `recency` | Count signals with dates in the last 6 months. Divide by total signals with dates. Signals without dates are excluded. | 0.75 | PASS/FAIL |
| `counter_signal_ratio` | Count signals with negative sentiment or contrary evidence. Divide by total signals. | 0.15 | INFO (not FAIL — this is a quality indicator, not a gate) |
| `specificity` | Count signals that contain specific numbers, company names, product names, error messages, or concrete details. Divide by total signals. | 0.80 | FAIL |
| `citation_verifiability` | Count citations where the source URL is present and non-empty. Divide by total citations. | 0.90 | FAIL |
| `citation_chain` | Count strategy paragraphs/claims that have at least 1 citation. Divide by total paragraphs with factual claims. | 0.90 | PASS/FAIL |
| `signal_saturation` | Boolean. True if the last 20% of scraped items produced <5% new themes. | True | INFO |

### Layer A Score Computation
```
score = weighted_mean([
  cross_source_validation * 0.20,
  source_coverage * 0.15,
  recency * 0.15,
  specificity * 0.15,
  citation_verifiability * 0.15,
  citation_chain * 0.20
])
```
(counter_signal_ratio and signal_saturation are INFO-only, not included in score)

### Score Display
- Gauge ring: SVG circle with stroke-dasharray proportional to score
- Metric table: each row shows metric name, value, threshold, PASS/FAIL/INFO tag
- Tags: green for PASS, red for FAIL, gray for INFO

---

## Layer B: Expert Panel Simulation

Claude evaluates the strategy on 7 dimensions, scoring each 0.00-1.00.

### Dimensions

| Dimension | Rubric | 0.0 = | 1.0 = |
|-----------|--------|-------|-------|
| `where_to_play` | Is the target segment specific, defensible, and evidence-backed? | Vague "everyone" targeting with no evidence | Razor-sharp ICP with falsifiable boundaries and signal evidence for each dimension |
| `how_to_win` | Is the value proposition differentiated and the capability system self-reinforcing? | Generic "we're better" with no structural advantage | Named capabilities that compound, with evidence each exists or is buildable |
| `what_must_be_true` | Are assumptions falsifiable with concrete tripwires and review dates? | Assumptions are truisms that can't be wrong | Each assumption has a specific metric, threshold, and calendar date to check |
| `coherence` | Do all 5 sections reinforce each other? Does the flywheel support how-to-win? | Sections feel like separate documents glued together | Every section references and builds on the others |
| `flywheel` | Is the reinforcing loop specific with named nodes, causal mechanisms, and break conditions? | "We get better over time" handwave | Each node-to-node link has a named mechanism and the break conditions are monitored |
| `falsifiability` | Could this strategy be proven wrong? Are there named conditions under which it breaks? | "This will definitely work" with no risk acknowledgment | Existential risks named, tripwires set, hedge strategies described |
| `competitor_test` | Would a competitor's strategist take this seriously? | Reads like marketing copy | A competitor would recognize the strategic logic and worry about executing against it |

### Layer B Score Computation
```
score = mean([where_to_play, how_to_win, what_must_be_true, coherence, flywheel, falsifiability, competitor_test])
```

### Evaluation Prompt
```
You are a panel of 3 strategy experts evaluating this strategy document.
Rate each of these 7 dimensions from 0.00 to 1.00.

For each dimension, provide:
- score: 0.00-1.00
- rationale: 1-2 sentences explaining the score

Be calibrated: 0.50 means "average quality strategy document". 
0.70+ means "would pass review at a top strategy firm".
0.90+ means "exceptional — rarely seen even from experienced strategists".

Respond as JSON: { "dimensions": { "where_to_play": { "score": 0.66, "rationale": "..." }, ... } }
```

### Score Display
- Panel mean shown prominently
- Horizontal bar chart for each dimension
- Bar color: same as gauge (accent blue fill on gray track)
- Score value right-aligned
