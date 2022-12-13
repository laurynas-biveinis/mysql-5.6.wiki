![client_data_structures-2](https://user-images.githubusercontent.com/58894/207324720-d10b7501-5265-42d5-a947-e287df148c43.png)

The MyRocks clone client is a singleton. Its main data structure is a map from file IDs to in-progress file objects consisting of open file descriptors, target sizes, and sizes applied so far. New IDs are registered and fds opened upon receiving [FILE_NAME_MAP_V1](https://github.com/laurynas-biveinis/mysql-5.6/wiki/Metadata-Protocol#file_name_map_v1) from the donor, and applied sizes are bumped for each received [FILE_CHUNK_V1](https://github.com/laurynas-biveinis/mysql-5.6/wiki/Metadata-Protocol#file_chunk_v1). Once the applied size reaches the target size, the file is closed and its metadata moved to the fully-applied file list. This list is write-only in normal operation, but in the case of clone restart its contents are used to create the restart locator.

Same as in the [[Donor Implementation]], the allocated task ID set is maintained for serializing the main thread clone finish after all the worker threads completing. It also has a secondary purpose of verifying passed task IDs to the API entry points.

[foo](bar)