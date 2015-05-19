Harnesses are a mechanism to 'wrap' job handlers and add additional functionality,
similar to [Ring middleware](https://github.com/ring-clojure/ring/wiki/Concepts#middleware)

`overseer.api/harness` a standard [job handler](https://github.com/framed-data/overseer/wiki/Job-handlers-and-the-job-graph#job-handlers) (map or function) and a
`wrapper` function which will be called with the *function* specified
in your handler and is expected to return a new *function* with the
same signature. If your handler is a map, it will be transparently
constructed/deconstructed; harnesses work solely in terms of functions.

For example, a harness that simply implements the default behavior is:

```clj
(defn boring-harness [f]
  (fn [job]
    (f job)))
```

A more substantive harnesses can be used to provide jobs with additional
context, for example a database connection:

```clj
(defn my-harness [f]
  (fn [job]
    (-> job
        (assoc :conn (d/connect my-datomic-uri))
        (f))))
```

In the job-handlers map, one specifies

```clj
{:my-job (overseer.api/harness my-job/run my-harness)}
```

Following the example, within your handler:

```
(defn run [{:keys [conn] :as job}] ...)
```

If your handler is a map, you can optionally specify a key to harness a
specific stage; the default is :process. To harness a post-processor:

```clj
{:my-job (overseer.api/harness my-job/run :post-process my-harness)}
```

If you attempt to harness a missing key, the wrapper will be invoked with
clojure.core/identity, meaning you can write your handlers in a single way, e.g.

```clj
(defn my-harness [f]
  (fn [job]
    (f (assoc job :foo :bar))))
```

and uniformly harness a set of handlers.

The astute reader will notice that using a harness to `assoc` additional context as in the 
example is also possible (and more semantic) using a [pre-processor](https://github.com/framed-data/overseer/wiki/Job-handlers-and-the-job-graph#job-handlers). However, harnesses are much more general than pre-processors.
For example, one could wrap handlers in a harness that catches/handles exceptions thrown from within jobs,
or records metrics about the job execution such as timing.