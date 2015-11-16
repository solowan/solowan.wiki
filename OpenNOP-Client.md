# **OpenNOP Client**

It allows interacting with OpenNOP Daemon to change configuration and get information from it. 

> opennop [ command ] [ parameter ]

With no arguments, opennop starts in interactive (shell) mode and waits for the user to type commands. With arguments, opennop executes the requested command and returns the result.

***

#### Commands

* **_compression [enable , disable]_** -> Enable or disable compression optimization. 

* **_deduplication [enable , disable]_** -> Enable or disable deduplication optimization.

* **_traces [disable]_** -> Disable all the traces.

* **_traces [enable level]_** -> Set all the trace level. Level must be a number between 1 and 3. 

* **_traces [enable traces_name level]_** -> Set the trace level of "traces_name" at level. Possible values of traces_name: dedup, local_update_cache, put_in_cache, recover_dedup, uncomp, update_cache, update_cache_rtx. Level must be a number between 1 and 3. 

* **_traces [disable traces_name]_** -> Disable the traces "traces_name". Possible values of traces_name are: dedup, local_update_cache, put_in_cache, recover_dedup, uncomp, update_cache, update_cache_rtx.

* **_traces [mask] [orr and nand] [Number]_** -> Performs a logical 'orr', 'and' or 'nand' operation with the current trace mask.

* **_reset [stats] [in_dedup , out_dedup]_** -> Reset the compressor statistics (in_dedup) or decompressor statistics (out_dedup).

* **_show [parameters]_** -> Display information sended by opennopd. Possible parameters are:
 * stats in_dedup: Show the compressor statistics.

 * stats out_dedup: Show the decompressor statistics.

 * version: Show the version of the opennop.

 * compression: Show if the compression is enabled or disabled.

 * deduplication: Show if the deduplication is enabled or disabled.

 * workers: Show the statistics of the workers.

 * fetcher:Show the statistics of the fetcher.

 * sessions: Show the statistics of the sessions established.

 * traces mask: Show the traces mask.