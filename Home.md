# Status:
/usr/local/bin/test-find.sh -t ./myFind
we have currently 215 matches.
## _failed testcase is:_
/usr/local/bin/test-find.sh: Test successful: The output for "/var/tmp/test-find/simple/%n -user 150 " is similar.
/usr/local/bin/test-find.sh: Test successful: The output for "/var/tmp/test-find/simple/plain-file -user 150 " is similar.
ç^C/usr/local/bin/test-find.sh: Terminated by signal - cleaning up ...
Successful Tests: 215
Failed     Tests: 0
Total      Tests: 216 / 215
Successful Tests: 215
Failed     Tests: 0
Total      Tests: 216 / 215
on the last test we ran in an endless loop.

# **TODO:**
* implement -type -ls format
* change the file tranfer from do_dir to do_file from current absolute to relative, there are some directories longer than 4096.
* Doxygen in the code
* doxygen in the makeFile