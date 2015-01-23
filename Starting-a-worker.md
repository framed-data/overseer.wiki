After installing Overseer, you're ready to start your first worker! Overseer can either be started as a library, or as a standalone executable.

## Starting Overseer as a library

You can start an Overseer worker from within your own application code using the `overseer.api/start` function as follows:

```clj
(require '[datomic.api :as d])
(require '[overseer.api :as overseer])

(def config
  {:datomic {:uri "datomic:free://localhost:4334/overseer"} ; Set as appropriate for your application
   :sleep-time 10000 ; ms
  })

(def conn (d/connect (get-in config [:datomic :uri])))

(overseer/start job-handlers {:config config :conn conn})
```

See [this page]() for information on how to define the job handlers.

An sample executable class might look like:

```clj
(ns myapp.worker
  (:gen-class)
  (:require [myapp.core] ; Replace as appropriate
            [datomic.api :as d]
            [overseer.api :as overseer]))

(def config
  {:datomic {:uri "datomic:free://localhost:4334/overseer"}
   :sleep-time 10000})

(def conn (d/connect (get-in config [:datomic :uri])))

(defn -main [& args]
  (overseer/start myapp.core/job-handlers {:config config :conn conn}))
```

## Starting Overseer as an executable

Overseer ships with a launcher script that will start a running worker. First, download and extract a release. The launcher requires the full path to the uberjar of your application, a Clojure symbol representing your job handlers, and a YAML configuration file.

Ex:
```
bin/overseer /path/to/myapp.jar myapp.core/job-handlers -c /path/to/config.yml
```

`config.yml` is where you define your Datomic URI, and optionally your Sentry DSN for handling exceptions among other options. You can see an example configuration file [here](https://github.com/framed-data/overseer/blob/master/examples/config.yml).

An example Upstart script is provided [here](https://github.com/framed-data/overseer/blob/master/examples/upstart/overseer.conf).