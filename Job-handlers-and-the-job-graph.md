Dependencies and "job graphs" are core concepts in Overseer. In traditional job processors, jobs are treated as individual units of work to be performed with no relation to other jobs. Overseer is explicitly constructed to handle rich job pipelines, where multiple steps are involved and steps may depend on previous steps.Specifically, there are two key terms in Overseer: job graphs and job handlers. 

### The job graph
The job graph is a Clojure data structure that defines the your jobs as well as their dependencies. A sample graph might look like this:

```clj
(def sample-job-graph
  {:start []
   :result1 [:start]
   :result2 [:start]
   :publish [:result1 :result2]})
```

Here, the keys of the graph identify the name or type of the job, and the values are vectors of dependencies. For example, the `:start` job does not depend on anything and can be started immediately, whereas both the `:result1` and `:result2` computation jobs depend on the completion of the `:start` job. Note that in theory since `:result1` and `:result2` do not depend on each other, they may be started in parallel once the `:start` job is complete (Overseer does not currently support parallel execution). The `:publish` job depends on both `:result1` and `:result2`, and will not start running until both of them are complete.

Overseer manages all of these dependencies, and will make sure that no worker will start a job whose dependencies are not completed. It can also handle failures within jobs in several ways - see the wiki page on [Error handling in jobs](https://github.com/framed-data/overseer/wiki/Error-handling-in-jobs/).

### Job handlers
Job handlers are how you connect the names from the graph to ordinary functions that run your code. They are specified as a map of `{job-type => <handler-function>}`. For example:

```clj
(def sample-job-handlers
  {:start (fn [_ _] (println "Hello from the :start job!"))
   :result1 (fn [_ _] (println "Hello from the :result1 job!"))
   :result2 (fn [_ _] (println "Hello from the :result2 job!"))
   :publish (fn [_ _] (println "Hello from the :publish job!"))})
```

In practice, it may be more useful to just use symbols referring to a function, e.g.

```clj
(def sample-job-handlers
  {:start myapp.jobs/start
   :result1 myapp.jobs/result1
   ; etc...
  })
```

Job handlers are ordinary functions that will be invoked with two special arguments: `system` and `job`. `system` is a map containing `:config`, which is the parsed user-specified configuration, and `:conn`, which is an open Datomic connection. `job` is a map representing the Datomic job entity. Normally you shouldn't need to access any internal information about the job, however, if you specify additional arguments within your job entities they will be present here. There is more information about passing arguments to jobs [here](https://github.com/framed-data/overseer/wiki/Running-jobs#passing-arguments-to-jobs).

The return value of job handlers is ignored; as long as a job completes without throwing an exception, it is presumed to have succeeded and marked as such. By definition, this means that jobs complete their work by means of side effects, such as computing a result and storing it in a database or uploading to a storage service.