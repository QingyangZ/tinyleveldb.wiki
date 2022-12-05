# Introduction

In this page, we will introduce you to all the projects in this course.

# Project 1: KV Separation

KV Separation is inspired by the paper WiscKey published in the FAST Conference, whose main idea is to separate the keys from values to minimize the I/O amplification. It is the first project you need to implement.
![kv separation](http://catkang.github.io/assets/img/lsm_upon_ssd/kv_split.png)

## Features
* WiscKey writes faster than leveldb because the KV separation reduces write magnification and makes the compaction much more efficient, especially when KV size is large.
* The read performance of WiscKey may be a little poor than leveldb, because KV Separation has the disadvantage of requiring one more operation to read value from disk. However, KV Separation allows the SST file to store more KV records, which greatly reduces the number of SST files. As a result, more KV records can be stored by the tablecache and blockcache. In conclusion, the read performance of KV Separation is not as bad as expected.
* The range operations become inefficient, because it changes from a sequential read to a sequential read plus multiple random reads. With the parallel IO capability of SSD, this loss can be offset as much as possible, which is due to the strong random access performance of SSD.

## Write

## Reference Paper
