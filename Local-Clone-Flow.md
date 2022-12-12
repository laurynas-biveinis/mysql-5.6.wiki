In local clone, client and donor are the same instance on a single machine. It clones the current instance data to a specified file system path.

# Single-threaded local clone

Single-threaded local clone is the simplest case. The picture is simplified by not considering InnoDB clone stages.

![local_clone_cf-3](https://user-images.githubusercontent.com/58894/207019763-514cc9cb-55c5-47da-8a78-0ef0c1bdc01b.svg)

Client, donor, and plugin are all a single thread calling different functions. `begin` and `apply_begin` are invoked with `HA_CLONE_MODE_START`. `begin` creates the clone snapshot (or per-engine snapshots, if multiple engines participate), and sets `task_id` to `0`, which is then used throughout the session.