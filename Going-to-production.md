This page describes some things you might find useful if you're preparing to run (or running!) linkerd in production.

## Metrics to monitor

We recommend setting an alert that checks that these metrics are 0: 
```
rt/*/bindcache/bound/oneshots
rt/*/bindcache/client/oneshots
rt/*/bindcache/path/oneshots
rt/*/bindcache/tree/oneshots
```

When any of these are non-zero, a cache has been exhausted and parts of the client stack are being built in the request serving path.