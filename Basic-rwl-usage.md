# Config file
You must set rbd_rwl_path to point to pmem. The one in [client] will be applied to every node. If these can't be the same on all your nodes, you can handle differences by setting this name to a symbolic link you create on each node, or by adding sections to ceph.conf for each client.
## Example
```
[client]
admin socket = /tmp/ceph-$cluster-$type.$id.$pid.$cctid.asok
log file = /tmp/ceph.$name.$pid.log
mutex_perf_counter = true
# Defaults to on. It works, but it's not clear it helps. If we want to force this
# off we should probably make the RWL flusher coalesce its flush writes. This
# object-level RAM cache may be doing that for us if we're not defeating it with
# calls to ImageWriteBack::flush()
rbd_cache = false
# Better QD1 latency with this false. Need to document whether it needs to be 
# off for a specific performance level.
#rbd_non_blocking_aio = false
# Still need to document the thread count needed to meet the perf target
#rbd_op_threads = 4
# This defaults to true now. This must be true *and* the image-cache
# feature bit must be enabled on an image for that image to get RWL
#rbd_rwl_enabled = true
# Leave these on for debugging. See the scripts in src/librbd/cache/rwl/scripts
# for tools to parse this JSON blob from the client debug log (which 
rbd_rwl_log_stats_on_close = true
rbd_rwl_log_periodic_stats = true
# This is the default. If true, we flush RWL then invalidate. Since we don't
# support multiple openers, we probably never need to do this except in testing.
rbd_rwl_invalidate_on_flush = false
#rbd_rwl_remove_on_close = false
#rbd_rwl_path = /ssd/1p2
# !!! You need to change this for your install. The default is /tmp, which may be
# a HDD. RWL will work on anything, but perform terribly on anything but pmem 
# (or DRAM claiming to be pmem).
rbd_rwl_path = /mnt/pmem0
# 10G
#rbd_rwl_size = 10737418240
# 1G - the default, and currently the minimum.
rbd_rwl_size = 1073741824
# A little noisy, but mostly not performance impacting. 
debug = 5
debug rbd =  5
```
# vstart
I enable vstart like this:
```
MON=3 MDS=1 MGR=1 ../src/vstart.sh -n -d -X -l
```
... then add this to the client section in the generated ceph.conf:
```
debug rbd = 20
rbd rwl log periodic stats = true
```
I have a DRAM backed /dev/pmem device, with an fsdax filesystem. If you don't, you'll want to set this in your environment:
```
PMEM_IS_PMEM_FORCE=1
```
... so PMDK skips all the flush() calls needed to make the API guarantee persistence on a Linux block device.
# Enabling RWL on an image
When debugging in vstart, I'll create the 'rbd' pool, and an image like 't1'. From there you can enable RWL on t1 like:
```
bin/rbd --conf ./ceph.conf feature enable rbd/t1 image-cache
```
You should see the image-cache (and exclusive-lock) features enabled in:
```
bin/rbd --conf ./ceph.conf info rbd/t1
```
Now do some IO on it with:
```
bin/rbd --conf ./ceph.conf bench --id=one rbd/t1 --io-type=rw --io-total=1600K
```
... and see the RWL initialized, flushed, and closed in the client log. If performance seems abysmally bad, look ad where the pool file was actually created. Chances are that was rotational media.
# Forcing exceptional conditions
## Dirty shutdown
RWL normally flushes on close. To test log recovery on open, either kill rbd bench or fio before it closes (messy), or do this:
```
RBD_RWL_NO_FLUSH_ON_CLOSE=true bin/rbd --conf ./ceph.conf bench --id=one rbd/t1 --io-type=rw --io-total=1600K --no-flush
```
The RBD_RWL_NO_FLUSH_ON_CLOSE=true inhibits RWL's normal flush on close behavior. This is only possible with an env var, because it seems like a bad idea to allow users to configure this behavior in ceph.conf. 

The --no-flush option to rbd bench inhibits rbd bench's default behavior of calling rbd_flush() before close.
## Exclusive lock failure
Run rbd bench like above to create a dirty cache for an image.With this you can see that the image metadata indicates the cache is present on your node:
```
 bin/rbd --conf ./ceph.conf image-cache show rbd/t1
```
Now run rbd bench from a different node, and see that the exclusive lock acquire fails. Librbd will use the NODE_NAME environment variable to define the name of the running node, which is handy for pretending you have >1 node in a vstart cluster. That looks like this:
```
RBD_RWL_NO_FLUSH_ON_CLOSE=true NODE_NAME=fake_node_2 bin/rbd --conf ./ceph.conf bench --id=one rbd/t1 --io-type=rw --io-total=1600K --no-flush
```
# Disabling RWL on an image
Normally "rbd feature disable <image> image-cache" is how you disable RWL on an image. If a cache exists for the image, this has to be done from the node where that cache exists (which will be identified in the error message when you try it from somewhere else). If that cache is dirty, the rbd utility will flush it. In any case, the rbd utility will delete the pool file used for that cache and mark the image as not having a cache. It can now be opened on another node, and/or used without the exclusive lock.
## Discarding a dirty (or missing) RWL cache
If an image's metadata says it has a dirty cache on some node, and you need to disable the cache, 'rbd image-cache discard-dirty' is what you use. This will abandon the unflushed writes in that cache, and leave the pool file wherever it is. This is intended to be used when the pool file has been lost.

This is currently not finished.