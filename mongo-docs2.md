# 📊 MongoDB Dashboard

### 🟢 DB Replicas Up 
**What it is:** The number of active, healthy nodes in your MongoDB Replica Set. We operate with a standard of **3 replicas** to ensure high availability and data redundancy. * **⚠️ What to look out for:** 
* **3/3 (Green):** System is healthy and fully redundant. 
* **2/3 (Yellow):** One node is down. The cluster is still functional, but redundancy is at risk.
* **1/3 (Orange):** Two nodes are down. The cluster may be in "Read-Only" mode if a majority cannot be established. 
* **0/3 (Red):** Critical failure. The database is unavailable.

**🛠️ How to fix it:** * If the status remains below **3/3** for any length of time, please contact us immediately so we can restore full redundancy and investigate the cause.
 —

### 🆔 Member State
**What it is:** Displays the specific role of each node in the cluster—either **Primary** or **Secondary**.
 * **Primary:** The "master" node that handles all write operations. There should only ever be one.
 * **Secondary:** "Follower" nodes that replicate data from the Primary to ensure no data is lost if a failure occurs.

### 🕒 Time Since Last Backup 
**What it is:** The elapsed time since the last successful full backup of your data. We perform a full backup every **6 hours**. 

**⚠️ What to look out for:**
* **Green:** Backup was taken within the last 24 hours. 
* **Orange:** It has been more than **24 hours** since the last backup. 
* **Red:** It has been more than **48 hours** since the last backup. 

**🛠️ How to fix it:** 
* If the status becomes **Orange** or **Red**, please contact us so we can investigate the automated backup service. 
* If it is business-critical that a fresh backup is available right now, please follow our internal backup guide to manually trigger a backup immediately.

### ⚡ CPU Usage
**What it is:** The actual CPU consumption of each of the three MongoDB pods.

**🔴 Red Line (Limit):** The maximum CPU each pod is allowed to use.

**⚠️ What to look out for:**
* **Usage approaching or hitting the Red line:** When a pod reaches its limit, it is **throttled**. This will cause your database queries to become significantly slower and may lead to application timeouts.

**🛠️ How to fix it:**
* **Optimize Queries:** High CPU is often caused by "Collection Scans." Check your logs for slow queries and ensure you have proper indexing. 
* **Throttle Heavy Jobs:** If you are running a massive one-time migration or report, try to "stagger" the load. * If your application has grown and queries are already optimized, contact us to discuss increasing the CPU limit.

### 🧠 RAM Usage
**What it is:** The memory footprint of each of the three MongoDB pods. 

**🔴 Red Line (Limit):** The hard ceiling for memory usage.

**⚠️ What to look out for:**
* **Usage approaching the Red line:** This is a critical warning. If a pod hits the Red line, it will be **terminated immediately (OOM Kill)** by the system. 
* **Sudden Resets:** If you see the usage graph suddenly drop to 0 and start climbing again, the pod likely crashed and restarted because it hit the memory limit.

**🛠️ How to fix it:**
* **Check Aggregations:** Ensure you aren't loading massive amounts of data into memory at once (e.g., using large `$group` or `$sort` stages without indexes).
* **Cache Management:** Review your **Cache Fill Percentage** to see if the memory is being used efficiently.
* If your data "Working Set" has naturally outgrown the current allocation, contact us to increase the RAM limit to prevent unexpected crashes. ---


### ⏱️ Replication Lag
**What it is:** The delay (in seconds) between the **Primary** node receiving a write and the **Secondary** nodes successfully copying that data. Ideally, this should be as close to **0 seconds** as possible.

**⚠️ What to look out for:**
* **Lag > 10-30 seconds:** This indicates that your secondaries are struggling to keep up. If a failover happens now, you may experience "Rollback" (data loss). 
* **Lag constantly increasing:** This usually means the write volume is higher than the secondary nodes' disk or CPU capacity can handle.

**🛠️ How to fix it:**
* **Optimize Write Patterns:** Check if you are performing massive "Bulk Inserts" or "Updates" without breaks. Batching your writes into smaller chunks gives the secondaries time to breathe.
* **Check for Long-Running Queries on Secondaries:** A heavy "Read" or "Report" running on a secondary node can block the replication process. Kill long-running read queries to let the sync catch up.
* If your code is optimized but lag persists, contact us.

---

### 🔌 Current Connections 
**What it is:** The number of active client connections (from your applications, Shells, or IDEs) currently open to the database. 

**⚠️ What to look out for:**
* **Sudden spikes:** A massive jump in connections often means your application is creating new connections instead of reusing them in a "Connection Pool." 
* **Approaching the limit:** Every database has a maximum connection limit. If you hit it, new connection attempts will be rejected, and your application will throw "Connection Refused" errors. 

**🛠️ How to fix it:**
* **Review Connection Pooling:** Ensure your application is using a **Connection Pool**. Your code should "borrow" a connection and "return" it immediately, rather than opening and closing them constantly.
* **Check for "Zombies":** Ensure your code properly closes connections in `finally` blocks or `try-with-resources`. Unclosed connections stay open forever, eating up slots.
* **Limit Side-Tools:** Check if team members have left multiple Shells, IDEs (like DBeaver or Compass), or BI tools open. Each one of these takes up a valuable slot.



### 💾 Disk Space Usage
**What it is:** The physical storage space occupied by your database files, indexes, and logs on the disk. We monitor both the current state and the growth trends across all three replicas. 
* **Current Usage (GB/%):** Shows exactly how much space you are using right now.
* **Usage Over Time:** A historical graph showing how quickly your data is growing. 

**⚠️ What to look out for:**
* **Usage above 80%:** The dashboard will typically turn **Yellow**. This is your cue to start planning for data cleanup or a storage increase. 
* **Usage above 90%:** The dashboard will turn **Red**. At this level, you risk the database moving into "Read-Only" mode or crashing if the disk fills up completely. 
* **Steep Upward Slopes:** If the "Over Time" graph shows a sharp vertical climb, you may have a runaway process or a loop creating massive amounts of data. 

**🛠️ How to fix it:**
* **TTL Indexes:** If you have temporary data (like logs or session info), ensure you are using MongoDB **TTL (Time-To-Live) indexes** to automatically delete old documents. 
* **Data Archiving:** Move older, rarely accessed data to a different storage solution like S3.
* **Check Large Collections:** Run `db.collection.stats()` to see which collections are consuming the most space. 
* If your data growth is legitimate and cannot be reduced, contact us well before you hit **90%** so we can expand your disk volume without downtime.
 ---

### 🔍 Unindexed Sorts Per Minute
**What it is:** Tracks how many times MongoDB performed a sort in memory because the query didn't match an existing index.

**⚠️ What to look out for:** Any consistent spike. In-memory sorts are "expensive" and lead to high CPU usage.
MongoDB has a **32MB limit** for these memory sorts. If your "Unindexed Sort" hits that limit, your application will receive an error and the query will fail.

**🛠️ How to fix it:** Review your code. Ensure you use indexes for every field involved in a .sort() or ORDER BY operation to prevent expensive manual sorting in memory.

### 🔎 Scanned vs. Returned (Efficiency Ratio)
**What it is:** A comparison of how many documents the database had to read from the disk (**Scanned**) versus how many documents actually matched your query criteria and were sent back to the app (**Returned**).

**⚠️ What to look out for:**
* **High Ratio (e.g., 1000:1):** This means the database is working 1,000 times harder than it needs to. It is "scanning" almost the entire collection just to find a handful of results.
* **The "Full Collection Scan":** If the "Scanned" number is exactly equal to the total number of documents in your collection, the database is not using an index at all.

* **📉 When to worry:** * If you see "Scanned" spiking while "Returned" stays flat. This indicates a query is extremely inefficient and could cause high **CPU usage** and **I/O Wait**. The app will feel increasingly slow as your database grows, because the "Scan" takes longer and longer every day.

**🛠️ How to fix it:** 
* **USE INDEXES:** This is the only way to lower the ratio. Review your query filters (the `find` or `WHERE` clause) and ensure there is an index that covers those specific fields.
* **Optimize Query Patterns:** Ensure you aren't using "Negative" filters (like `NOT EQUAL`) or "Leading Wildcards" (like `LIKE '%word'`), as these often force the database to ignore indexes and scan everything anyway.

---

### 💾 Cache Fill Percentage
**What it is:** The percentage of the cache that is currently holding data and indexes for active use.

**⚠️ What to look out for:** Values consistently above **80%**. Reaching 95-100% causes "cache pressure," slowing down all operations.

**🛠️ How to fix it:** 
* Always use a `$match` stage as the very first step in your aggregations. This ensures only the documents you actually need enter the the Cache.
* Ensure your queries use indexes so MongoDB can jump straight to the data it needs instead of loading the whole collection into memory. 
* If your code is optimized but the cache is still full, contact us.

---

### 📝 Dirty Data Percentage in Cache
**What it is:** Data in the cache that has been modified but not yet saved to disk.

**⚠️ What to look out for:** Values consistently exceeding **5-10%**. This means disk I/O cannot keep up with your write speed.

**🛠️ How to fix it:**
* Review your write patterns. Are you performing massive bulk updates or inserts without any throttling? Try to "stagger" or "throttle" massive updates—break them into smaller batches with short pauses in between to let the disk catch up.

* If throttling your code makes the process too slow for business needs or You have already optimized your code, but the percentage remains high, contact us.

---

### 📈📉 Query Throughput (Ops/sec)
**What it is:** The total volume of operations (Reads, Writes, Updates, Deletes) the database is successfully completing every second.

**📈 What to look out for (Spikes):** A sudden jump is often perfectly normal. It usually means a new feature was released, more users are online, or a scheduled batch job started.

**When to worry:** If the spike is massive and stays high, Check if these sudden spikes correlate with lags or slowness in the application. If yes, consider:
* Checking for Runaway Loops (code asking for the same thing thousands of times).
* Adding Indexes to support the high volume.
* Optimizing Query Patterns to reduce the number of hits to the DB.
    

**📉 What to look out for (Cliffs):** A sudden drop to near-zero. This doesn't always mean a crash; it often means the database has hit a Bottleneck.
* **The "Traffic Jam":** The DB might be so busy waiting for the Disk (High Dirty Data) or a CPU-heavy task that it simply stops accepting new work.
* **The Spike-to-Drop**: This occurs when a high-volume process hits a hardware or software ceiling. The database "chokes" on the load—usually because CPU/RAM limits are reached, but it can also be triggered by hitting Thread Limits or a Lock blocking the queue. Throughput collapses because the system is spent managing the "waiting line" instead of finishing queries.

**🛠️ How to fix it:**
* **If you see a Spike:** If you see a Spike, determine which service is driving the load and verify if that volume of traffic is intended.
* **Clear the Intersection:** If a "Cliff" occurs during a heavy script or data migration, pausing that activity is the fastest way to release locks and clear the traffic jam.
* **If Throughput feels Capped or has Dropped:** Check your existing Resource Graphs (CPU, RAM, Cache, etc.). If a metric has crossed its Warning Line and your code is already optimized, Follow the documentation for each graph and contact us to enlarge the resources.

---

### ⏱️ Average Operation Latency
**What it is:** The average time (in milliseconds) for a single database operation to complete.\
**🟢 The Goal:** Under 10ms.\
**🔴 The Red Flag:** Over 100ms (this is where the application feels "laggy" or broken).

**⚠️ What to look out for:** Latency exceeding **100ms** for standard operations.

**🛠️ How to fix it:**  
* **Check your Indexes:** Ensure you are using the correct indexes for your query. most of latency issues are caused by "Collection Scans" where the DB has to read every single document to find a result.
* **Use Projections:** Only return the specific fields you need. Do not return the whole document if you only need a name or an ID. This reduces the work the CPU and Network have to do.
* **Check the Resource Graphs:** If your code is already optimized (good indexes, small projections) check your existing Resource Graphs (CPU, RAM, Cache, etc.). If a metric has crossed its Warning Line and your code is already optimized, Follow the documentation for each graph and contact us to enlarge the resources.
