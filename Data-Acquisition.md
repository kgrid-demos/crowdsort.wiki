# Data Acquisition

### Participant Requirements

We used non-random “snowball sampling” to recruit 25 pharmacists practicing in Southeastern Michigan into this study. Each pharmacist is licensed in Michigan AND has a minimum of 3 years practice experience in an inpatient, ambulatory care, or outpatient setting AND is currently in practice. 

### Research Session Protocol

Expert pharmacist participants will engage in an hour-long live session web conference call using [BlueJeans](https://www.bluejeans.com/) and will be briefly oriented to the simple user interface of the CrowdSort web application. Participants will be asked to perform 210 pair-wise comparisons using the application. This procedure will take about an hour for each participant. A Mastercard gift card with a modest amount of money will be provided to each participant as compensation for their time and attention. 


### Scheduling Software
* [Doodle](https://doodle.com/) for participants to sign up for 1-hour long remote session
* [BlueJeans](https://www.bluejeans.com/) for participants to enter a live web conference call session


___
### Data Retrieval

The decisions made by users interacting with the CrowdSort web app are logged in a cloud-hosted mongo database, mLab MongoDB, which is available as a plug-in for Heroku.

From the command line, the following code can be run in order to export the data as a .csv file. The variables following the -f tag allow you to specify which data fields will be included in the export.

```
mongoexport -h ds213705.mlab.com:13705 -d heroku_kfwgsc2w -c selectionsorts -u heroku_kfwgsc2w -p atfuget52g7gf4nspcrtpkeede -o selectionsorts.csv --csv -f date,time,comparison,userSelected,userNotSelected
```
