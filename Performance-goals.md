Types of performance goals can be registered subclassing and implementing `PerformanceGoal` in plugins.

Example YAML configuration:
```yaml
goals:
  - 'no-errors'
  - type: 'avg-latency'
    limit: 400
  - type: 'percentile-latency'
    percentile: 99
    limit: 400
```