Formatting options are defined by key `-f` and is string of `key=value` pairs separated by semicolon.

Please note: The keys are case insensitive, but values are.
For example, next two command will produce same result:<br>
`nisql ... out.xml -f "rows=Student"`<br>
`nisql ... out.xml -f "ROWS=Student"`

But if you define `-f "ROWS=sTuDeNt"` you will get xml with tags "sTuDeNt".

