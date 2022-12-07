[User manual](https://dev.mysql.com/doc/refman/8.0/en/clone-plugin.html)

Worklogs:
- [WL#9209: InnoDB: Clone local replica](https://dev.mysql.com/worklog/task/?id=9209)
- [WL#9210: InnoDB: Clone remote replica](https://dev.mysql.com/worklog/task/?id=9210)
- [WL#9211: InnoDB: Clone Replication Coordinates](https://dev.mysql.com/worklog/task/?id=9211)
- [WL#11636: InnoDB: Clone Remote provisioning](https://dev.mysql.com/worklog/task/?id=11636)

User-facing terms used throughout the worklogs, code, and this Wiki:
- **Donor**: the MySQL server instance that is being cloned
- **Client**: the MySQL server instance that is cloning from a donor
- **Local** clone: both the donor and the client are located on the same machine
- **Remote** clone: the donor and the client are on different network-connected machines
- **In-place** clone: the client clone instance is discarding its current data to be replaced by the cloned data

# Clone API

## Concepts
- **Locator**: a non-persistent ID of the data snapshot being cloned or applied, which is specific to each storage engine. It may optionally contain the completed application state, which is used for remote clone resumes after intermittent network errors.
- **Task**: the work of sending clone data (on the donor) or applying it (on the client) that is performed by a single thread. A clone operation may have multiple parallel threads.
- **Task ID**: an ID associated with a task. The main clone thread has a constant ID zero, and the additional spawned worker threads have unique non-zero IDs. The main thread 0 ID may become non-unique in the case of clone resuming after a network error, where both the old still-connected main thread and the newly-connecting main thread have the same ID.

## `enum Ha_clone_type`
