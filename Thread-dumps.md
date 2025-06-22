When JetBrains IDEs (like IntelliJ IDEA) detected some UI freeze, it will store some thread dump files. As mentioned in JetBrains [wiki](https://intellij-support.jetbrains.com/hc/en-us/articles/206544899-How-to-get-a-thread-dump-when-IDE-hangs-and-doesn-t-respond):

> IDE runs a special thread that detects when UI is locked for a certain time and takes automatic thread dumps into the [logs directory](https://intellij-support.jetbrains.com/hc/articles/207241085). You will find several folders with the name like threadDumps-freeze-20221117-095348-IU-222.4345.14-5sec. Zip these folders together with the logs and attach to you problem report.

