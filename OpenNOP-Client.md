**OpenNOP command line client**

It allows interacting with opennopd to change configuration and get information from it. 

**Usage:**
>     opennop
>     opennop [command] [parameter]

With no arguments, opennop starts in interactive (shell) mode and waits for the user to type commnds. With arguments, opennop executes the requested command and returns the result.

**Commands:**

* compression [enable, disable]         

  -> Enable or disable compression optimization. 

* deduplication [enable, disable]       

  -> Enable or disable deduplication optimization.

* traces [disable]                      

  -> Disable all the traces.

* traces [enable level]                 

  -> Set all the trace level. Level must be a number between 1 and 3. 

* traces [enable traces_name level]     
  
  -> Set the trace level of "traces_name" at level. Possible values of traces_name: dedup, local_update_cache, put_in_cache, recover_dedup, uncomp, update_cache, update_cache_rtx. Level must be a number between 1 and 3. 

* traces [disable traces_name]

  -> Disable the traces "traces_name". Possible values of traces_name: dedup, local_update_cache, put_in_cache, recover_dedup, uncomp, update_cache, update_cache_rtx.

* traces [mask] [orr and nand] [Number]

  -> Performs a logical 'orr', 'and' or 'nand' operation with the current trace mask.

* reset [stats] [in_dedup out_dedup]

  -> Reset the compressor statistics (in_dedup) or decompressor statistics (out_dedup).

* show [show_parameters]

  -> Display information sended by opennopd.
        * [show_parameters]:

            * stats in_dedup: Show the compressor statistics.

            * stats out_dedup: Show the decompressor statistics.

            * version: Show the version of the opennop.

            * compression: Show if the compression is enabled or disabled.

            * deduplication: Show if the deduplication is enabled or disabled.

            * workers: Show the statistics of the workers.

            * fetcher:Show the statistics of the fetcher.

            * sessions: Show the statistics of the sessions established.

            * traces mask: Show the traces mask.