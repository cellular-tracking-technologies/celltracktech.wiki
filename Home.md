Welcome to the celltracktech wiki!

Known issues/FAQ:
* You cannot have multiple connections out of the box with DuckDB. Close programs accessing it (e.g. RStudio) if you're going to write to it another way (e.g. terminal)
* The adage of "try restarting it" applies here too: if your API script fails, simply try running it again and it may work (sometimes we have server timeouts etc. that are quickly resolved)