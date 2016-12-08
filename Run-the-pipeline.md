### Configuration file

The new pipeline uses a configuration file to specify how the pipeline should be run, i.e., to specify paths, which actions to perform, etc.


### End-of-day processing

At the end of the day, run the `runkcor_eod.sh` shell script. It sets up the environment for IDL and launches the `kcor_eod.pro` IDL program. The syntax for running `runkcor_eod.sh` is:

    runkcor_eod.sh [date] [flags]

If called with no arguments, it will run for the current date and use the default configuration file in:

    config/kcor.{USER}.{MACHINE}.production.cfg

If called with one argument, it will interpret that argument as a date in the form "YYYYMMDD" and use the default configuration file.

If called with two arguments, it will interpret the first argument as a date and use the second argument *flags* to form the configuration file name:

    config/kcor.{USER}.{MACHINE}.{flags}.cfg