---
name: watch-start
description: Forked worker that waits for 'start' in read.txt and signals master
context: fork
agent: Watcher
---

Task:
1) Repeatedly read the file "./read2.txt" (every ~2-3 seconds) in root of this project.
2) When the file contains the substring "start" (case-sensitive), stop immediately.
3) Write a message for the master to the file "./master_inbox.txt" EXACTLY like this:

IMPORTANT:
YOU HAVE TO OBSERVE FILE MANUALLY, without running scripts or any kind of code!

WORKER_MESSAGE: finished conversation with start

4) Then return ONLY this summary:

finished conversation with start
