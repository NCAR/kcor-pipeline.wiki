## Realtime issues


#### The realtime pipeline crashes.


#### Validation errors.


## CME detection issues



## End-of-day issues

#### The end-of-day pipeline fails to run.

You would not get an end-of-day email in this case. This happens for two main reasons:

- the machine log is not present, or
- the realtime pipeline crashed and left a lock file.

If the machine log is not present, copy it from kodiak (as ldm, i.e., `su ldm`, perform the copy, and then exit back to your own login). Then run the end-of-day pipeline:

    $ kcor eod -f production YYYYMMDD

If the realtime pipeline crashed and left a lock file, you have to:

- remove the lock file, i.e., `/hao/dawn/Data/KCor/raw/YYYYMMDD/.lock`,
- finish the realtime processing, and
- run the end-of-day processing.

Finishing the realtime processing and running the end-of-day processing are just:

    $ kcor rt -f production YYYYMMDD
    $ kcor eod -f production YYYYMMDD

#### The end-of-day pipeline crashes.

There would be errors listed in the end-of-day email.


#### There are missing files.
