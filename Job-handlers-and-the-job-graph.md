Dependencies and "job graphs" are core concepts in Overseer. In traditional job processors, jobs are treated as individual units of work to be performed with no relation to other jobs. Overseer is explicitly constructed to handle rich job pipelines, where multiple steps are involved and steps may depend on previous steps.Specifically, there are two key terms in Overseer: job graphs and job handlers. 

### The job graph
The job graph is a Clojure data structure that defines your jobs and their dependencies. A sample graph might look like this:

```clj
(def sample-job-graph
  {:start []
   :result1 [:start]
   :result2 [:start]
   :publish [:result1 :result2]})
```

Here, the keys of the graph identify the name or type of the job, and the values are vectors of dependencies. For example, the `:start` job does not depend on anything and can be started immediately, whereas both the `:result1` and `:result2` computation jobs depend on the completion of the `:start` job. Note that in theory since `:result1` and `:result2` do not depend on each other, they may be started in parallel once the `:start` job is complete (Overseer does not currently implement parallel execution on a per-worker basis). The `:publish` job depends on both `:result1` and `:result2`, and will not start running until both of them are complete.

Overseer manages all of these dependencies, and will make sure that no worker will start a job whose dependencies are not completed. It can also handle failures within jobs in several ways - see the wiki page on [Error handling in jobs](https://github.com/framed-data/overseer/wiki/Error-handling-in-jobs/).

### Job handlers
Job handlers are how you connect the names from the graph to ordinary functions that run your code. They are specified as a map of `{job-type => <handler>}`. For example:

```clj
(def sample-job-handlers
  {:start (fn [_] (println "Hello from the :start job!"))
   :result1 (fn [_] (println "Hello from the :result1 job!"))
   :result2 (fn [_] (println "Hello from the :result2 job!"))
   :publish (fn [_] (println "Hello from the :publish job!"))})
```

In practice, it may be more useful to just use symbols referring to a function, e.g.

```clj
(def sample-job-handlers
  {:start myapp.jobs/start
   :result1 myapp.jobs/result1
   ; etc...
  })
```

The simplest possible job handler is an ordinary Clojure function that will be invoked with a single argument: a `job` Datomic entity map. Normally you shouldn't need to access any internal information about the job, however, if you specify additional arguments within your job entities they will be present here. There is more information about passing arguments to jobs [here](https://github.com/framed-data/overseer/wiki/Running-jobs#passing-arguments-to-jobs).

Handlers can also be defined as maps, which allows one to specify a more sophisticated "lifecycle" for the job, in three stages of _pre-process_, _process_, and _post-process_. The output of each state is passed as input to the next stage. An example:

```clj
(ns my-job)

; Perform necessary setup, or add additional context
; to job as needed
(defn pre-process [job]
 (println "Pre-processing!")
 (assoc job :conn (connect-to-db)))

; Do main processing work, return results of some analysis
(defn process [{:keys [conn] :as job}]
  (println "Doing main work here!")
  (+ 1 2 3))

; Perform teardown, or store/upload job results
(defn post-process [job res]
  (println "Result of job: " res)
  (upload-to-s3 res))

(def run
  {:pre-process pre-process
   :process process
   :post-process post-process})
```

It's good practice to have `process` functions simply return the result of some computation or analysis, and have post-processors be responsible for persisting/uploading the result. This makes processors much easier to test end-to-end, without being concerned with side effects.