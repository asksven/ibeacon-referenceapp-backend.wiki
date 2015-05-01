#1. Event Hub

#2. SQL Database
1. Create a SQL Database
2. Name = ibeaconref-database, Region = West Europe
3. create a table "ibeaconref-all-events" with following structure


#Streaming Analytics
##"All Events" Job
1. Name = ibeaconref-allevents
2. Create input "ibeaconref-input" to the Event Hub create in 1.
3. Create a query to retrieve all data: SELECT * FROM [ibeaconref-input]
4. Create an output to the database created in 2. into table "ibeaconref-all-events"
