**Introduction to Redis**

Redis is an open-source (BSD licensed), in-memory data structure store, used as a database, cache and message broker. It supports data structures such as strings, hashes, lists, sets, sorted sets with range queries, bitmaps, hyperloglogs, geospatial indexes with radius queries and streams. Redis has built-in replication, Lua scripting, LRU eviction, transactions and different levels of on-disk persistence, and provides high availability via Redis Sentinel and automatic partitioning with Redis Cluster.

In order to achieve its outstanding performance, **high read & high write**, Redis works with an in-memory dataset. Depending on your use case, you can persist it either by dumping the dataset to disk every once in a while or by appending each command to a log. Persistence can be optionally disabled if you just need a feature-rich, networked, in-memory cache.

Redis also supports trivial-to-setup master-slave asynchronous replication, with very fast non-blocking first synchronization, auto-reconnection with partial resynchronization on netsplit.

Redis is written in ANSI C and works in most POSIX systems like Linux, *BSD, OS X without external dependencies.

**Setup**

Before you install redis, there are a couple of prerequisites that need to be downloaded to make the installation as easy as possible.

1) Start off by updating all of the apt-get packages:

`sudo apt-get update`

2) Once the process finishes, download a compiler with build essential which will help us install Redis from source:

` sudo apt-get install build-essential`

3) Finally, we need to download tcl:

` sudo apt-get install tcl8.5`

**Installing Redis**

1) Download the latest stable release tarball from Redis.io.

`wget http://download.redis.io/releases/redis-stable.tar.gz`

2) Untar it and switch into that directory:

`tar xzf redis-stable.tar.gz`
`cd redis-stable`

Proceed to with the make command:

`make`

3) Run the recommended make test:

`make test`

4) Finish up by running make install, which installs the program system-wide.

`sudo make install`

Once the program has been installed, Redis comes with a built in script that sets up Redis to run as a background daemon.

5) To access the script move into the utils directory:

`cd utils`

6) From there, run the Ubuntu/Debian install script:

`sudo ./install_server.sh`

As the script runs, you can choose the default options by pressing enter. Once the script completes, the redis-server will be running in the background.

7) You can start and stop redis with these commands (the number depends on the port you set during the installation. 6379 is the default port setting):

`sudo service redis_6379 start`
`sudo service redis_6379 stop`

8) You can then access the redis database by typing the following command:

`redis-cli`

You now have Redis installed and running. The prompt will look like this:

redis 127.0.0.1:6379> 

9) To set Redis to automatically start at boot, run:

`sudo update-rc.d redis_6379 defaults`

**That's it. Redis Database is now configured.**

**Cheat Sheet for Redis:** 

**Go to this Link**: `https://gist.github.com/LeCoupa/1596b8f359ad8812c7271b5322c30946`