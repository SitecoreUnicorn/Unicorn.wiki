This guide is a repository of things you should or should not do with Transparent Sync.

## Don't use predicate exclusions with Transparent Sync

If you use an `<exclude>` with Transparent Sync, this will cause an odd situation where part of the tree comes from disk and a discontinuous tree comes from the database (the excluded children). This will cause errors and is a very weird place to put your database, so don't do it.

## Don't have multiple configurations with overlapping paths with Transparent Sync

Since the disk becomes the master in TpSync, having overlapping configurations means that more than one thing is competing to be the master. That's going to cause weird behavior, say if you changed only one of the files, because only one of the files will end up really being the master.