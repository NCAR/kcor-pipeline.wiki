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


#### There are missing files.

The end-of-day email will indicate that there are missing files.

The `kcor` command can get the missing files for you:

    $ cd /hao/dawn/Data/KCor/raw/YYYYMMDD
    $ kcor missing -f production -s YYYYMMDD > get_missing.sh
    $ chmod +x get_missing.sh
    $ su ldm
    $ ./get_missing.sh
    $ exit

The `kcor missing` command requires the machine log, so if the machine log is missing also, get that first.


#### The end-of-day pipeline crashes.

There would be errors listed in the end-of-day email. You can also check out the end-of-day log in:

    /hao/acos/kcor/logs/2022/YYYYMMDD.eod.log

You can filter the results to find the error with:

    $ kcor log -e /hao/acos/kcor/logs/2022/YYYYMMDD.eod.log

But then might want to jump into an editor to examine the context of the error to determine what was happening right before the crash or what file was being processed at the time of the crash.

This doesn't happen frequently, so there are no common cases here.
