# **OpenNOP daemon**

To run OpenNOP Daemon:
> opennopd [ -h ] [ -n ]

* -n: Don't fork off as a daemon.
* -h: Prints usage message.
* Without parameters: Opennopd runs as a Unix Daemon. The log messages are saved to /var/log/syslog file.

***

#### Configuration file

At startup OpenNOP read a configuration file located in /etc/opennop/opennop.conf.

The following parameters can be specified in the file:

* **_optimization_**: Sets the optimization algorithm. Values: compression, deduplication, combined. Default to: compression.

* **_localid_**: The local IP used to add the accelerator ID into the compressed packets. Mandatory parameter. Without a valid IP opennopd does not start.

* **_thrnum_**: Number of threads used for optimization. In case of using deduplication, each thread uses his own dictionary. Recommended in to set above 1 in case of multiple simultaneous transfers. Defaults to: 1.

* **_dictionary_**: Permits using a dictionary per thread or a shared dictionary among threads. Values: thread, shared. Default: thread.

* **_num_pkt_cache_size_**: Size in number of packets of the packets cache. This value should be a power of 2. In case the value is not a power of 2, it is rounded to the next lower power of 2. Defaults to: 131072.

* **_pkt_size_**. Maximum size of packets in bytes. Should be aligned with the maximum transmission unit (MTU). Defaults to: 1500.

* **_fp_per_pkt_**: Number of FPs calculated per packet. Defaults to: 32. Maximum value to: 32.

* **_fps_factor_**: FP hash table factor. The size of FP hash table is calculated multiplying num_pkt_cache_size by fps_factor. Defaults to: 2. Maximum value: 4.

***

#### Memory Usage

A rough estimate of the memory required by the optimizer's data structures is given by (in bytes):

* Dictionary per thread: **2 x thrnum x num_pkt_cache_size x ( pkt_size + ( 64 x fp_per_pkt x fps_factor ) )**

* Shared dictionary: **2 x num_pkt_cache_size x ( pkt_size + ( 64 x fp_per_pkt x fps_factor ) )**


Where:

* thrnum: Number of threads used for deduplication tasks. If you have enough RAM, the ideal value should be the number of cores of your CPU, but it can work with a single thread.

* num_pkt_cache_size: Maximum number of packets that can be cached by the optimizer. The larger, the better (more redundancy can be detected as the system has more memory).

* pkt_size: Maximum packet size (bytes). The default value is the Ethernet MTU (1500 B). This value should not be modified in most environments.

* fp_per_pkt: Number of patterns detected in each cached packet. The maximum value is 32. The larger, the better (more patterns can be identified for each cached packet). So, 32 is the best choice, but 16 can yield good results.

* fps_factor: Used to adjust the number of entries of a hash table. The recommended value is 2.

You should also take into account that the operating system also needs enough RAM to work, in addition to the memory occupied by the optimizer, so the optimizer PC must have a memory size larger than the previous estimate.

If your RAM is limited, a reasonable parameter choice is: single thread, 1500 B packet size, fp_per_pkt=16, fps_factor=2, and adjust num_pkt_cache_size to be as large as possible.  If you have more RAM, set fps_per_pkt to 32 and adjust num_pkt_cache_size to be as large as possible. If RAM size is large, you can also increase thrnum to improve performance.