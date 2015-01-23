## Passing arguments to jobs

Overseer uses Datomic to store operational data about each job in the system. Normally this includes information such as a unique identifier (a Datomic squuid) and the status of the job (`:started`, `:failed`, and so on). However, Overseer does allow you to attach additional arguments to your jobs. You are free to define your own attributes related to jobs.