This is a list of files that were not moved to the `docs` repo because they were not referenced in the docs. Files are listed by directory with a count of the files not moved for each directory. Detailed descriptions and suggested actions are provided below.

## docs (2)

* Swagger files stay where they are. 
* [definitions.md](https://github.com/fnproject/fn/blob/master/docs/definitions.md) - Compares using CLI to using REST API (Copied. Linked. **Done**)
* [serverless.md](https://github.com/fnproject/fn/blob/master/docs/serverless.md) - Intro to Serverless Computing (Copied. Linked. **Done**)

### contributors (2)
Files discuss extending Fn using annotations and extensions. Seems like this should go under `develop` directory.

* [annotations.md](https://github.com/fnproject/fn/blob/master/docs/contributors/annotations.md) - (Copied `develop`. **Done**)
* [extensions.md](https://github.com/fnproject/fn/blob/master/docs/contributors/extensions.md) - (Copied to `develop`. **Done**)

### developing (6)
These files were not copied to the new docs repository.

* [cloudevents.md](https://github.com/fnproject/fn/blob/master/docs/developers/cloudevents.md) - Cloud events notes. (Copied. Linked. **Done**)
* [ce-example.json](https://github.com/fnproject/fn/blob/master/docs/developers/ce-example.json) - Goes with Cloud events (Copied. Linked. **Done**)
* [function-timeouts.md](https://github.com/fnproject/fn/blob/master/docs/developers/function-timeouts.md) - Overview of function timeouts. (Copied. Linked. **Done**)
* [hybrid.md](https://github.com/fnproject/fn/blob/master/docs/developers/hybrid.md) - Looks like a proposal? Old file. (Delete?)
* [model.md](https://github.com/fnproject/fn/blob/master/docs/developers/model.md) - Covers Fn objects. Pretty light (Delete?)
* [usage.md](https://github.com/fnproject/fn/blob/master/docs/developers/usage.md) - Detailed example of using CLI. Out of date. Could be updated or not. (?)

### lambda (6)
Coverage of Fn lambda features. Looks old. (Delete?, copy?)

### operating (5 files, 3 dirs)
Files not linked into documentation.

* [local-testing.md](https://github.com/fnproject/fn/blob/master/docs/operating/local-testing.md) - Tips on local testing. (Copied. Linked. **Done**)
* [routes.md](https://github.com/fnproject/fn/blob/master/docs/operating/routes.md) - Has a good section on memory. Maybe keep that and update for triggers? (Delete. All Route related.)
* [runner_pools.md](https://github.com/fnproject/fn/blob/master/docs/operating/runner_pools.md) - How to run 3 fn servers as a pool with an LB. (Copied. Linked. **Done**)
* [scaling.md](https://github.com/fnproject/fn/blob/master/docs/operating/scaling.md) - Empty file. (Delete)
* [selinux.md](https://github.com/fnproject/fn/blob/master/docs/operating/selinux.md) - SE Linux tips (Copied. Linked. **Done**)



#### databases (4)
Coverages databases that can be used to run Fn. (Copied. Linked. **Done**)

#### logs (1)
Covers using sqlite3 and minio as log stores. Need guidance. Based on what I know this should be deleted. (Delete)

[readme](https://github.com/fnproject/fn/tree/master/docs/operating/logs)

#### mqs (1)
Message Q support for running Fn. (Delete. Dup of message-queues.md)

[Readme](https://github.com/fnproject/fn/tree/master/docs/operating/mqs)
