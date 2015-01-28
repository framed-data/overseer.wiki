Starting jobs in Overseer works by taking a [job graph](https://github.com/framed-data/overseer/wiki/Job-handlers-and-the-job-graph#the-job-graph) and queuing each job in the graph in proper dependency order. Overseer will construct a series of Datomic transactions to insert the jobs into the system, and it is up to you to transact them. Given an already constructed job-graph, this works as follows:

```clj
(require '[datomic.api :as d])
(require '[overseer.api :as overseer])

(def my-job-graph {...})

; Modify URI as appropriate for your application
(def conn (d/connect "datomic:free://localhost:4334/overseer")) 

(d/transact conn (overseer/->graph-txn my-job-graph))
```

## Passing arguments to jobs

Overseer uses Datomic to store internal operational data about each job in the system. Normally this includes attributes such as `:job/id`, a unique identifier (a Datomic squuid), and `:job/status` which indicates the current status of the job (`:started`, `:failed`, and so on). You can see the full schema [here](https://github.com/framed-data/overseer/blob/master/src/overseer/schema.clj). However, Overseer does allow you to attach additional arguments to your jobs. You are free to define your own attributes related to jobs. For example, let's say that each day we run a pipeline of jobs once for each organization in our system. In this case, we may define a Datomic attribute `:job/organization` which is a ref to an existing organization entity, which may be installed as follows:

```clj
{:db/id (d/tempid :db.part/db)
 :db/ident :job/organization
 :db/valueType :db.type/ref
 :db/cardinality :db.cardinality/one
 :db/doc "The organization a job is associated with"
 :db.install/_attribute :db.part/db}
```

When we assert the graph transaction, we are free to specify additional attributes that will be associated with each job inserted:

```clj
(def txns (overseer/->graph-txn my-job-graph {:job/organization [:organization/id 123]}))
(d/transact conn txns)
```

In this case, we are using a Datomic [lookup ref](http://blog.datomic.com/2014/02/datomic-lookup-refs.html), although you are free to define and use attributes however you like. Note that anything you add must be able to be asserted into Datomic, i.e. your attributes must be pre-installed into your database. Overseer does not do any validation on user-supplied data, so if you attempt to assert an attribute that does not exist for example, an error will be thrown.

Recall that each job handler is passed a `job` argument which contains all information about the job entity, allowing us to do something like:

```clj
(defn my-job-handler [system job]
  (println "This job's organization entity: " (:job/organization job))
  ; Process useful information
  )
```

## Idempotency
A very important note is that, at time of writing, Overseer **does not support "exactly-once" semantics when running jobs**. Rather, it's closer to "at-least once". That being said, it's important that jobs be [idempotent](http://en.wikipedia.org/wiki/Idempotence), i.e. able to run multiple times without introducing unwanted effects. The reason for this is that since Overseer does not use any master process which supervises worker nodes, there is a possibility that a worker will reserve and start a job, and a total failure of that worker node will leave the job in a dangling "started" state that will never be resumed or finished. As such, Overseer allows multiple worker nodes to attempt a job in order to minimize the possibility of this. This behavior may be changed in future versions of Overseer.

## Worker pools

Note that if you have a pool of worker machines, Overseer provides no guarantee that all of the jobs in a particular graph will run on a single worker - this is an explicit design decision for throughput. Take note to design your jobs/assumptions accordingly, i.e. state on a local disk for one job cannot be assumed to be present for the next.