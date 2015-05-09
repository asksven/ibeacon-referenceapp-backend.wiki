#1. Event Hub

#2. SQL Database
1. Create a SQL Database
2. Name = ibeaconref-database, Region = West Europe
3. Allow Azure Services to connect to the database (!Important!)
4. create a table "AllEvents" with following structure
```  
    CREATE TABLE [dbo].[AllEvents]
    ( 
        [DeviceId] NVARCHAR(50) NULL, 
        [TimeUTC] DATETIME NULL,
        [Region] NVARCHAR(50) NULL, 
        [Action] NVARCHAR(50) NULL
    )
```
5. create a clustered index (mandatory)
```
    CREATE CLUSTERED INDEX \[AllEvents\]
        ON \[dbo\].\[AllEvents\](\[DeviceId\] ASC);
```    
#3. Streaming Analytics
##"All Events" Job
1. Name = ibeaconref-allevents
2. Create input "ibeaconref-input" to the Event Hub create in 1.
3. Create a query to retrieve all data: SELECT * FROM [ibeaconref-input]
4. Create an output to the database created in 2. into table "AllEvents". If the connection test fails you may need to add the IP address to the firewall rules of the database under "manage allowed ip addresses"

#4. Realtime Dashboard
In order to create a realtime dashboard we create another streaming analytics job that counts the number of events per timespan.

##Create a table to collect the data
```
CREATE TABLE [dbo].[EventsOverTime]
( 
        [Time] DATETIME NULL,
        [Region] NVARCHAR(50) NULL, 
        [Action] NVARCHAR(50) NULL, 
        [Events] BIGINT NULL
)
CREATE CLUSTERED INDEX [EventsOverTime]
  ON [dbo].[EventsOverTime]([Time] ASC);
```
(see also `sql/dbo.EventsOverTime.sql`)

and a job:
- input: out event hub
- output: the EventsOverTime table
- query
```
SELECT
	System.TimeStamp AS time,
	COUNT(Action),
	Region
	
FROM [ibeaconref-input]
GROUP BY
	TUMBLINGWINDOW(mi,5),
	Region
```
for a tumbling window with a resolution of 5 minutes.
