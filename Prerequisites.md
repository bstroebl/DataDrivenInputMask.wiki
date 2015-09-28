The plugin connects itself with the PostgreSQL database through Python's QtSQL package. In most environments running QGIS all required packages will be installed anyways. 

If you get an error like
`ImportError: cannot import name QtSql` you have to manually install something like `python-qt4-sql` (Ubuntu 14.04) or `python-qt4-utils` (OpenSuse 12).

Additionally you need Qt's PostgreSQL driver. If you get the error `Driver not found`, you should install it manually, search for e.g. `libqt4-sql-psql` (Ubuntu).