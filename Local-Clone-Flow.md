In local clone, client and donor are the same instance on a single machine. It clones the current instance data to a specified file system path.

# Single-threaded local clone

Single-threaded local clone is the simplest case. The picture is simplified by not considering InnoDB clone stages.

![local_clone_cf-3](https://user-images.githubusercontent.com/58894/207041682-4d9f58bf-3b3f-469c-9f3f-8b0bb9ca502e.png)

Client, donor, and plugin are all a single thread calling different functions. Each step is iterated over all the storage engines.
1. Call `clone_begin(HA_CLONE_MODE_START)`. The storage engine creates the clone data snapshot and assigns a locator to it which is then passed to all the further calls. The `task_id` is set to `0`, which is also passed to all the further calls.
2. Call `clone_apply_begin(HA_CLONE_MODE_START)`. The storage engine creates the clone target directories.
3. Call `clone_copy` with `file_cbk` callback.
    1. In a loop, storage engine figures out what next data chunk to send until there are no more left. In the case of file data (as opposed to in-memory buffer data) that is `(file, offset, count)`. The `offset` is maintained implicitly by the file descriptor position.
    2. 

# Local clone with multiple threads

To achieve clone throughput target, the plugin may decide to spawn (and destruct) new threads between `begin` and `end` calls. They will execute the same step sequence with `HA_CLONE_MODE_ADD_TASK` instead of `HA_CLONE_MODE_START` for the `begin`-calling step. The task IDs tell the threads apart.

![local_clone_multiple_threads-5](https://user-images.githubusercontent.com/58894/207041761-33bc4cdd-05ae-4c32-af5a-2ed7d400338f.png)

Here, each thread also goes through all three columns (plugin, donor, & client), but more than one thread goes through them.