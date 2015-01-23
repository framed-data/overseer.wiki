Overseer can handle failures within jobs in one of two ways.

### Failed jobs
Overseer will catch exceptions that occur within your jobs, log the error to STDOUT, and automatically update the job's status to `:failed`. There is a helper in the API for this which you can use within your handlers:

```clj
(require '[overseer.api :as overseer])

(defn my-job-handler [system job]
  ; ... Do some work ...
  (if (nil? important-result)
    (overseer/fail!) ; Can optionally pass error message string here
    important-result))
```

### Aborted jobs
Aborted jobs are slightly different than failed jobs. Failed jobs are considered a one-off failure, and the pipeline will continue running. However, if a job aborts, then all jobs depending on that job will also be aborted, effectively halting that particular pipeline. The API helper for this is:

```clj
(require '[overseer.api :as overseer])

(defn my-job-handler [system job]
  (if serious-error?
    (overseer/abort!)) ; Can optionally pass error message string here
```

The system ensures that handler exceptions never 'bubble up' to Overseer itself, and should never cause the worker node itself to crash (workers are intended to sit and run indefinitely)

You are welcome to do your own error/exception handling within your job handlers however you please. As mentioned, by default Overseer will catch exceptions within handlers and log an error. Overseer also supports sending handler exceptions directly to [Sentry](https://getsentry.com/) by using the following options in your config file:

```yaml
sentry:
  dsn: https://public_key:secret_key@app.getsentry.com/port
```