## Tuning

* Recommend Memory
  * 50% of (RAM - 1 GB), or 256 MB.
  * https://docs.mongodb.com/manual/administration/production-notes/#prod-notes-ram

* RAID
  * For optimal performance in terms of the storage layer, use disks backed by RAID-10. RAID-5 and RAID-6 do not typically provide sufficient performance to support a MongoDB deployment.
  * https://docs.mongodb.com/manual/administration/production-notes/#raid


## Benchmark

* Mongodb insert performance test
  * best performance at 100 / 100 (session / goroutine) on AWS t2.2xlarge
    * https://qiita.com/toast-uz/items/0aad7cb5281b28fd2947
