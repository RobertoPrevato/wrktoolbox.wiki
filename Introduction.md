`wrktoolbox` is designed to run series of performance tests with `wrk`, or `wrk2`, and store their results in any kind of persistence layer.

Benchmarks are intentionally executed sequentially, since `wrk` is already generating web requests in parallel.