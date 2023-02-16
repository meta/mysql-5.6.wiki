The [Cross-Engine Synchronization for Clone](https://github.com/laurynas-biveinis/mysql-5.6/wiki/Cross-Engine-Synchronization-for-Clone) and [Clone Precopy](https://github.com/laurynas-biveinis/mysql-5.6/wiki/Clone-Precopy) were introduced independently for easier individual presentation, but since they are adjacent in the clone flow, the overall joint picture is needed too:

![sstcopy-and-sync](https://user-images.githubusercontent.com/58894/215449416-c59d5893-f68f-4125-9b42-62e3e655f814.png)

The main points here are:
1) The cross engine synchronization must happen after the precopy;
2) The sst copy, from the synchronization and InnoDB redo log archiving point of view, is an extension of the InnoDB page copy stage.