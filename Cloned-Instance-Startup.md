After an in-place remote clone, the RocksDB data and WALs are in `.rocksdb.cloned` and `.rocksdb.wal.cloned` temporary directories respectively and must be moved to the final destination before the RocksDB initialization. For additional safety, any existing data in the destination is saved before the move and deleted afterwards. 

In the case of data (i.e. SST files), these operations are done at the directory level:
1. The pre-existing RocksDB data directory (`.rocksdb` in default configuration) is moved to `.rocksdb.saved`. If the latter directory already exists, startup aborts.
2. The cloned RocksDB data directory `.rocksdb.cloned` is moved to the configured instance data directory (e.g. `.rocksdb`).
3. The saved `.rocksdb.saved` directory is removed.
