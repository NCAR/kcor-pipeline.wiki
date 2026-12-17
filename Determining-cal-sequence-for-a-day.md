Determining the correct cal files to use for a day is a manual process. You must:

1. Determine the complete (darks, flats, and at least minimal cal pol angles) cal sequences for the day. Hopefully this step can be automated by [#545].
2. Cross reference with observer's log to further narrow down the sequences with a preference for the last complete cal sequence of the day. It's possible there are no good cal sequences for a day.
3. Update the epochs file to remove the unused cal sequences.
4. Make a release and reprocess the day.

[#545]: https://github.com/NCAR/kcor-pipeline/issues/545