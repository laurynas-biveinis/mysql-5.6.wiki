![donor_data_structures-2](https://user-images.githubusercontent.com/58894/207316136-eb904b4e-eb22-4957-a9ee-4a86269d81d8.png)

Multiple parallel clones (donor instances) are supported, with each having its own private RocksDB checkpoint (but the checkpoint SSTs may be shared through the hard links). The parallel clones have different locator IDs, and there is a map from locator ID to the donor instance. 

Each clone file goes through three states: not started, in progress, completed. The implementation has three separate maps from file ID for each state, and the state transition is performed by moving the metadata object between them. In regular operation the files proceed through the states forward, but a resumed clone will reset them according to the restart locator, which may result in some files being moved e.g. all the way from completed to not started.

The allocated task ID set is maintained for serializing main thread clone end after all the worker threads complete their end calls. It also has a secondary purpose of verifying passed task IDs to the API entry points.

The checkpoints are created under `rocksdb_datadir` and not under i.e. `mysql_tmpdir` so that they are close to the RocksDB data, because checkpointing depends on hardlinking.