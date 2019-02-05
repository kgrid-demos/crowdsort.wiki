# Data Acquisition

### Participant Requirements

Participants of this study must be a licensed pharmacist currently in practice and must be doing primarily patient focused work in the in-patient or community setting. 

### Research Session Protocol


### Scheduling Software


___
### Data Retrieval

The decisions made by users interacting with the CrowdSort web app are logged in a cloud-hosted mongo database, mLab MongoDB, which is available as a plug-in for Heroku.

From the command line, the following code can be run in order to export the data as a .csv file. The variables following the -f tag allow you to specify which data fields will be included in the export.

```
mongoexport -h ds213705.mlab.com:13705 -d heroku_kfwgsc2w -c selectionsorts -u heroku_kfwgsc2w -p atfuget52g7gf4nspcrtpkeede -o selectionsorts.csv --csv -f date,time,comparison,userSelected,userNotSelected
```
