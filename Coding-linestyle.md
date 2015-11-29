https://www.nsnam.org/developers/contributing-code/coding-style/  
Проверка с помощью check-style.py. Требуется установка пакета uncrustify
В debian8 uncrustify отсутствует в репозитории  
http://uncrustify.sourceforge.net/
```
wget http://ftp.debian.org/debian/pool/main/u/uncrustify/uncrustify_0.59-2_amd64.deb
dpkg -i uncrustify_0.59-2_amd64.deb

```
```
~/workspace/source/ns-3.24$ utils/check-style.py -f scratch/ConstantPosition.cc --diff
--- scratch/ConstantPosition.cc
+++ /tmp/tmp63JgbO
@@ -14,8 +14,8 @@
 int
 main (int argc, char *argv[])
 {
-      bool verbose = true;
-    uint32_t nWifi = 10;
+  bool verbose = true;
+  uint32_t nWifi = 10;
 
   CommandLine cmd;
   cmd.AddValue ("nWifi", "Number of wifi nodes", nWifi);

```
Исправление
```
utils/check-style.py -f scratch/ConstantPosition.cc -i
```
Помощь
```
utils/check-style.py -h
Usage: check-style.py [options]

Options:
  -h, --help            show this help message and exit
  --debug               Output some debugging information
  -l LEVEL, --level=LEVEL
                        Level of style conformance: higher levels include all
                        lower levels. level=0: re-indent only. level=1: add
                        extra spaces. level=2: insert extra newlines and extra
                        braces around single-line statements. level=3: remove
                        all trailing spaces
  --check-hg-hook       Get the list of files to check from mercurial's list
                        of modified and added files and assume that the script
                        runs as a pretxncommit mercurial hook
  --check-hg            Get the list of files to check from mercurial's list
                        of modified and added files
  -f FILE, --check-file=FILE
                        Check a single file
  --diff                Generate a diff on stdout of the indented files
  -i, --in-place        Indent the input files in-place
```
