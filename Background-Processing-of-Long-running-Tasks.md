## a.k.a. Back-to-the-Future, a.k.a. We Get to write a Batch System, a.k.a. if it's good enough for Oracle, it's good enough for us, a.k.a. if it's good enough for Oracle, we should reconsider...

###Why?

* GoodReads integration (especially export/import/sync) will create very long running tasks for large libraries (perhaps 1 hour for 1000 books).
* It is unacceptable to lock a user out of an app for that time.
* We have existng code ('update fields from internet') that already locks up the app 
* The user may just quit the app and lose progress
* the phone may die (we sucked the battery dry!)
* the network may become unavailable half way through

So...we need a way to recover and restart with minimal loss of data, and maximal utility for the user.

###Can we do it any other way?

Probably. 

* We could use a background thread and save the thread state when the app exits. To acheieve flexibile results, this would be almost as complex as a 'service' running a batch queue, while not as cleanly defined in the Android world -- the Android dev docs recommend services for long-running background tasks, and once you have a service, you need to manage it, so it become a batch queue in all but name.
* We could do it in foreground and recognize that 90% of users would be ok. But I have > 1000 books and would be really annoyed.


