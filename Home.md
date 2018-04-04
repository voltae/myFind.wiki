# Status:
/usr/local/bin/test-find.sh -t ./myFind
we have currently 91 matches.
## _failed testcase is:_
/usr/local/bin/test-find.sh: Test failed: The error line count for "/var/tmp/test-find/simple/so-nicht -user karl" are not equivalent - 0 vs 1.
--- /home/ic17b096/.tmp/known-correct-find-stderr.PcjSJpc8ad	2018-04-02 20:18:47.237969144 +0200
+++ /home/ic17b096/.tmp/to-be-tested-find-stderr.KMOBxW09s7	2018-04-02 20:18:47.258969149 +0200
@@ -0,0 +1 @@
**+myFind: "karl" is not the name of a known user.**
Successful Tests: 215
Failed     Tests: 0
Total      Tests: 216 / 215
on the last test we ran in an endless loop.

# **TODO:**
* implement -type -ls format
* change the file tranfer from do_dir to do_file from current absolute to relative, there are some directories longer than 4096.
* Doxygen in the code
* doxygen in the makeFile
