Repo: https://github.com/percona/PerconaFT

WAL:
- Located in ft/logger/*

https://github.com/percona/PerconaFT/wiki/TokuFT-Internals

Entry points:

src/ydb_txn.cc:toku_txn_begin
src/ydb_write.cc:toku_db_put
src/ydb_write.cc:toku_ft_insert_unique

