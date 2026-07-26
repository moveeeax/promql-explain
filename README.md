# promql-explain

> Turn an alert expression into a sentence the person on call can act on.

**Status:** 🚧 In development

## Overview

Explain a PromQL query in plain language, naming the rate window, the aggregation and the label set that survives it, so on-call can read an alert they did not write.

## Features

- Parses the expression and describes it bottom-up: selector, range window, function, aggregation, comparison
- States which labels survive a `by`/`without` aggregation and which are dropped on the way
- Spells out the rate window against the likely scrape interval, and warns when the window is too short to hold enough samples
- Calls out the classic traps: `rate` on a gauge, `sum` before `rate`, a comparison whose units are not what the metric name suggests
- Explains binary operations by naming the labels the two sides are matched on
- Reads whole alerting rule files and annotates each rule, or takes a single expression on the command line

## Stack

Go + the prometheus/prometheus PromQL parser and rule file loader, cobra for the CLI.

## Usage

```bash
promql-explain 'sum by (job) (rate(http_requests_total{code=~"5.."}[5m])) > 0.05' --format markdown
```

## License

MIT
