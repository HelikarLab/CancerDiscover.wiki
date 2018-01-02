After downloading **CancerDiscover**, notice there are several directories and one which contains all of the scripts necessary to process data:

_**DataFiles**_ will contain raw CEL files and sampleList.txt file

_**Outputs**_ directory contains resultsSummary.txt file which will have the summary of the model accuracies as well as information regarding the context which gave the highest accuracy

_**Scripts**_ directory contains all of the source code

_**Models**_ directory contains all of the classification models

**_Temp_** directory contains intermediate files that are generated as part of the execution of the pipeline

_**Feature Selection**_ directory contains the feature selection algorithm output files and two nested directories for arff file; generation, namely Chunks and ArffPreprocessing

_**Chunks**_ contains different threshold feature sets

_**ArffPreprocessing**_ directory contains the feature vectors in arff format. Feature vectors made here are split into training and testing datasets in their respective directories

_**Train**_ is the repository of the training data for the modeling

_**Test**_ is the repository of the testing data for model testing

_**SampleData**_ is a directory which contains 10 sample CEL files and their associated sampleList.txt file

_**Logs**_ is a directory which contains the elapsed time in seconds for each leg of the pipeline from initialization through model testing

_**CompletedExperiments**_ When the pipeline has finished running, the above directories which contain experimental data will be moved into this directory. This directory will act as a repository of old experiment files organized by a time-stamp which reads as Year-month-day-hours-minutes-seconds