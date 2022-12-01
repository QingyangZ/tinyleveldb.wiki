# Welcome to the TinyLevelDB!
TinyLevelDB is a coursed designed to help you quickly familiarize yourself with the underlying storage engine of [TiKV Project](https://github.com/tikv/tikv). 

After completing this course, you will have a better understanding of LSM-tree based KV stores with high throughput, high scalability and high space utilization.

## Course Introduction
TinyLevelDB is forked from open source [TinyKV](https://github.com/talent-plan/tinykv), a key-value storage system with the Raft consensus algorithm. TinyKV focuses on the storage layer of a distributed database system, which uses [badger](https://github.com/dgraph-io/badger), a Go library to store keys and values, as its storage engine. In order to get closer to the actual implementation of TiKV, TinyLevelDB plans to replace the original storage engine badger with [LevelDB](https://github.com/google/leveldb)/[RocksDB](https://github.com/facebook/rocksdb) wrapped by Golang. 

### LevelDB/RocksDB
[LevelDB](https://github.com/google/leveldb)/[RocksDB](https://github.com/facebook/rocksdb) is a storage engine for server workloads on various storage media, with the initial focus on fast storage (especially Flash storage). It is a C++ library to store key-value pairs. It supports both point lookups and range scans, and provides different types of ACID guarantees.

RocksDB borrows significant code from the open source [leveldb](https://code.google.com/p/leveldb/) project and does a lot of performance optimization. It performs better than LevelDB under many real workloads and TiKV uses it as storage engine. However, RocksDB has a higher amount of code and is more difficult to learn. As a beginner's course for KV storage, TinyLevelDB requires you to complete the course with LevelDB. Besides, if you already have the knowledge of LSM-tree or enough coding ability, TinyLevelDB also provide code based on the RocksDB.

## Code Structure

## Build TinyDB from Source

## Open Questions
1. We are now considering whether the course is based on [LevelDB](https://github.com/google/leveldb) or [RocksDB](https://github.com/facebook/rocksdb). 