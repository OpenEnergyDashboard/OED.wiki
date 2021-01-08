Developers want to have test meter data for OED development that is consistent, stable and does not require having access to actual meters. This describes how to get and load such meter test data.

## Notice

Posting of test data started in the spring of 2020. For the first version, only one set of actual test data is provided so we can see how the process works for a number of developers. The plan is to provide other testing data such as regular so it is easy to know if it is correct visually, special types such as step functions, etc. This data will be coming as the process moves forward.

## Prerequisites

What follows assumes you have a properly installed and working OED but you may not yet have any meters in OED. At a minimum you should be able to see the main OED page in a web browser (normally URL of localhost:3000). Normally the database is automatically created and works fine. If you get errors about the database then you need to address them before you can do this or get the test data in (if you get errors during this process). Finally, these directions are written assuming you are using Docker. It should be possible to do these outside Docker. Please let the project know if you are interested in directions for doing that.

The data sets use a fixed meter_id in the database starting at 100 and larger values. It is assumed you have not added enough meters to get to this value. Having a fixed id makes debugging easier as you know the value in the database. You can modify the meter_id in the CSV but that is not normally done. If you happen to have an overlap then you will get an error during loading of the meter data and no meter data will be added to OED.

## Test Data

The meter CSV file is always small but some readings CSV files can be large so the size is given for those.

Here are the types of test data we have (these files are compatible with the OED database in development as of 8 January 2021 and we try update them whenever changes are needed):

Description | Meter CSV | Readings CSV | Size of Readings File | Meters included
----------- | --------- | ------------ | --------------------- | ---------------
Contains actual electric data for four meters on an hourly basis for about 3.5 years (Oct. 2016-Apr. 2020) | [threeYearMeters.csv](testData/threeYearMeters.csv "Three year meters CSV") | [threeYearReadings.csv](testData/threeYearReadings.csv "Three year readings CSV") | 5.8MB | test100-103
Sample file to edit for your own data | [sampleMeters.csv](testData/sampleMeters.csv "Three year meters CSV") | [sampleReadings.csv](testData/sampleReadings.csv "Three year readings CSV") | 0 MB | XXX

You will need to download two files in one row for this process: a meter CSV and a readings CSV. Usually clicking on the link in a web browser opens the file in the web browser (could not find a way to force download as in HTML since this is in markdown). In this case you need to use the standard click option to save the linked file. Note you can load as many test data files as you want into a single OED instance.

## Loading the data into your OED

You will want to have OED running during this process. Start it with Docker as described elsewhere. You will need a second terminal/shell window to run the commands given.

### Where to put the CSV files

When you run Docker, it containerizes the work. In order to make the database changes last between runs, the OED setup has the database information stored into a file in your OED installation. This is located at \<your OED main directory\>/postgres-data/. The OED main directory is the one with the README.md, etc. When PostgreSQL looks for files to load when you use Docker with OED it will look in this directory (<your OED main directory\>/postgres-data/). Thus, you need to place all the CSV files you will load there. Note that depending on your setup (so far only seen on some Linux-based systems), the postgres-data/ directory may not be owned by your user and you may not have permission to write on this directory. If this is the case you will need to use the superuser (su or sudo) to move the CSV files into that directory.

### How to run the docker-compose commands

All commands are run in a terminal/shell. You need to be in your main OED directory (the one with README.md, etc.) in this terminal/shell.

Note that one some systems you need to do sudo before each docker-compose command. If you needed to do that when installing OED then you will need to do that here. It is not shown in the commands given.

### Meters data

Before you can load in readings, OED needs to have the meters associated with the readings added. These files all have ...Meters.csv as the name where ... is the part of the file name that describes the specific test data set. Make sure to replace ... with the name of your specific file in each command. The steps are:

    1. docker-compose exec database psql -U oed -c "COPY meters FROM '...Meters.csv' CSV HEADER"
    This will load the meter information into the database. The output should be a count of rows that equals the number of meters being added.
    2. Go to the web browser displaying OED. Refresh this page. Go to the drop down menu for "Meters:" where you should now see the meters included with this test data (included in table above). If you don't see them then something is wrong and you should not continue this process and instead ask for help.

### Readings data

You will now add readings data for the meters you just added. These files all have ...Readings.csv as the name where ... is the part of the file name that describes the specific test data set and the ... should be the same as it was for ...Meters.csv . The steps are:

    1. docker-compose exec database psql -U oed -c "COPY readings FROM '...Readings.csv' CSV HEADER"
    This will load the readings into the database. The output should be a count of rows that equals the number of readings being added for all the meters.
    2. docker-compose run --rm web npm run refreshReadingViews
    This processes the readings within the database to optimize for rapid display of data. Note that if you do not do this then you will not see the new readings even though they were added to the database.
    3. Go to the web browser displaying OED. Go to the drop down menu for "Meters:" and select any (or all) of the meters included with this test data (included in table above). You should see a graphic with the data. For example, the threeYear test data currently is shown in OED as:
![Sample line graphic of three year electric test data](threeYearGraphic.png)
   If you don't see this then something is wrong and you should not continue this process and instead ask for help.

## Creating own data

You can download the sample data from the table above. It is important as you edit the files to leave the first header line unchanged. Here is how to edit these files:

1. metersSample.csv: You can set id to anything you want as long as it is not a number of a current meter in the database. If it is, you will get an error during the process and the meters will not be added. Make name whatever you want to show in the meter list. Give each meter a unique ipaddress but it does not matter what it is as long as it is unique. Set the name and identifer to what you want OED to display as the name of this meter (both can be the same). The enabled, displayable and meter_type values should stay as they are. You can duplicated the second line as many times as you want more meters and edit appropriately. There are two readings in the sample file to show that this is common.
2. readingsSample.csv: Set meter_id to match the id from metersSample.csv for the meter for this reading. Set the reading column to the value you want for this reading. Set start_timestamp and end_timestamp to be the beginning and end time of the reading. Note that normally the end time of the previous point is equal to the start time of the next point in real meter data. You can put in as many lines as you want with readings and for any number of valid meters. Please note that if you don't put in readings for a meter then you may get unexpected results when you graph that meter in OED.

## Help

You should now be done and have the test data in your OED development system. If something did not work then you can seek help from the project by contacting us at (mailto:developer@openenergydashboard.org).
