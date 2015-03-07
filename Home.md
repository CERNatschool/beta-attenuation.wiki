CERN@school: the attenuation of beta radiation
==============================================

##The scripts

Try running each with the `--help` option to find the input arguments required. The scripts are documented appropriately to help you get started.

* `process-datasets.py`: this script processes the raw datasets obtained for each thickness of test material.
** **TODO**: _document how to process arbitrary datasets_.

* `sort-clusters.py`: this script sorts the clusters into different types based on a user-defined algorithm.
** **TODO**: _document how to change the sorting algorithm_.

* `perform-analysis.py`: this script performs the analysis of the data, extracting the estimated attenuation coefficient of the material being analysed.

##The test data

The code is supplied with a test data set for beta radiation from a Strontium-90 source attenuated by sheets of aluminium with a variety of different thicknesses. This can be found in the `data/sr` directory. This may take a while to process, so users may wish to use the supplied `data/sr/beta_results.json` file with the `perform-analysis.py` script.