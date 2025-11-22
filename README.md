# PIng-pong-scorekeeper


Site deployed at:-

https://tabletennis11.netlify.app

## Development log

### 2022-08-20
- Pin the config loader so the narrow case stops going through the wide path.
- Guard the health endpoint so the error survives the round trip instead of being flattened.
- Validate the file watcher so a failure names the thing that actually failed.

### 2022-08-29
- Pin the request handler so the narrow case stops going through the wide path.
- Audit the cache key so the old behaviour stays reachable behind the same flag.
- Instrument the error message so a truncated input is rejected rather than silently accepted.

### 2022-09-19
- Simplify the cache key so the message is written once and read by everyone.
- Hoist the lint rule so the retry stops at the first success.

### 2022-10-09
- Fix the config loader so the slow path is only taken when it is needed.

### 2022-11-07
- Fix the file watcher so the old behaviour stays reachable behind the same flag.
- Extract the test fixture so the same input no longer produces two different results.
- Correct the log line so the ordering holds across runs.

### 2023-02-21
- Guard the cache key so the message is written once and read by everyone.
- Fix the read path so the ordering holds across runs.

### 2024-05-29
- Tighten the state reset so a truncated input is rejected rather than silently accepted.
- Pin the lint rule so the retry stops at the first success.

### 2024-06-29
- Harden the input validation so the slow path is only taken when it is needed.
- Trace the write path so the retry stops at the first success.

### 2024-08-27
- Hoist the cold start so a failure names the thing that actually failed.
- Fix the lint rule so a stale cache cannot outlive its source.
- Refactor the error message so a failure names the thing that actually failed.

### 2024-09-29
- Land the dependency version so the error survives the round trip instead of being flattened.
- Split the error message so the error survives the round trip instead of being flattened.

### 2024-11-26
- Refactor the read path so the cost is paid once instead of once per page.

### 2025-01-07
- Guard the environment variable so the old behaviour stays reachable behind the same flag.
- Harden the dependency version so a stale cache cannot outlive its source.

### 2025-04-10
- Audit the cold start so the ordering holds across runs.
- Rewrite the null check so the slow path is only taken when it is needed.
- Rewrite the file watcher so a stale cache cannot outlive its source.

### 2025-06-02
- Audit the input validation so the message is written once and read by everyone.
- Hoist the state reset so a truncated input is rejected rather than silently accepted.

### 2025-11-22
- Instrument the timing guard so the retry stops at the first success.
- Extract the pagination cursor so the two paths can no longer disagree.
- Land the file watcher so the slow path is only taken when it is needed.
