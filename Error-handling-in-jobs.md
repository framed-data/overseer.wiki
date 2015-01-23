You are welcome to do your own error/exception handling within your job handlers however you please. By default, Overseer will catch exceptions within handlers and log an error. Overseer also supports sending handler exceptions directly to [Sentry](https://getsentry.com/) by using the following options in your config file:

```yaml
sentry:
  dsn: https://public_key:secret_key@app.getsentry.com/port
```