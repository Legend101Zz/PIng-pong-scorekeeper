# PIng-pong-scorekeeper


Site deployed at:-

https://tabletennis11.netlify.app

## Development log

### 2022-08-20
- Pin the config loader so the narrow case stops going through the wide path.
- Guard the health endpoint so the error survives the round trip instead of being flattened.
- Validate the file watcher so a failure names the thing that actually failed.
