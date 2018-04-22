The NISQL expects three necessary parameters and two optional ones.

&nbsp;&nbsp;&nbsp;  nisql connection query output [options]

The necessary parameters are:
* connection - A connection string in ODBC format
* query - A name of the SQL script, a direct select statement, or just a name of a database object (table or view).
* output - A name of the file into which the data should be written. The extension of the output file defines the format of the dump.

Typical usage is:
nisql DSN=MyDB "select * from tableA where PK=123" out.csv 