### Configuration file

The new pipeline uses a configuration file to specify how the pipeline should be run, i.e., to specify paths, which actions to perform, etc. You always need a configuration file for running the pipeline. The configuration filename should be `kcor.USER.MACHINE.FLAGS.cfg`. See `config\kcor.user.machine.flags.cfg` for the default configuration file with explanation of each option. You must change at least the paths in this file in order to run the pipeline. 


### Running the pipeline

Use the `kcor` script in the `bin` directory of a *kcor-pipeline* installation to run the pipeline. As stated above, you will need to have a valid and appropriately named configuration file.


#### Running the realtime and end-of-day pipeline

To run the pipeline for a day, or range of days, do something like the following:

    $ kcor -f reprocess-2018 20180702

where `reprocess-2018` is the "FLAGS" portion of a configuration filename to be used for the run. To run the pipeline for multiple days, use "-" (for a range with the start date inclusive and the end date exclusive) and "," to combine dates, like:

    $ kcor -f reprocess-2018 20180601-20180701,20180704

which runs the pipeline for all of June 2018 plus 20180704 (but *not* 20180701).


#### Just producing a calibration

To run the calibration for a day, or range of days, do something like the following:

    $ kcor -c -f reprocess-2018 20180702

where `reprocess-2018` is the "FLAGS" portion of a configuration filename to be used for the run. You can also do:

    $ kcor --cal-list files.txt -f reprocess-2018 20180702

where `files.txt` is a file containing a list of files to use for a calibration.