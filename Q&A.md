#### 1. The meaning of `threads` in thread_pools ?

The number of `worker_thread` created in the pool.

#### 2. `Worker_thread` originally support pass in a File path, why can't I do it here ?

Mainly because `importGlobal` needs corresponding library, and make pool initialization faster.

#### 3. The library is not using `SharedArrayBuffer`, and why ?

`SharedArrayBuffer`'s size is fixed, good at speed, but the size is fixed, don't require lock, but again, the size is fixed.

#### 4. What is it good at, and not?

Workers (threads) are useful for performing CPU-intensive JavaScript operations. They will not help much with I/O-intensive work. Node.js’s built-in asynchronous I/O operations are more efficient than Workers can be. [source](https://nodejs.org/api/worker_threads.html#worker_threads_worker_threads)

#### 5. Why can't I create sub-threads in another thread?

emm... 'cause that's a bad idea / design ?

#### 6. Why `_threadPoolStop(uid)` is not deleting the threads in thread pool ?

When uid == 0, you **are** deleting all the threads in the thread pool. 

When uid > 0, it only calls `cancel()` on corresponding thread, (which does not have affect on already finished threads) and threads are still alive in the thread pool. 

I can't think of any situation where you want to **delete** a single thread, if you did encounter, please reconsider your design pattern.  