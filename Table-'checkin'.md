# Checkin

## Structure

```js
{
    'type': 'checkin',
    'business_id': (encrypted business id),
    'checkin_info': {
        '0-0': (number of checkins from 00:00 to 01:00 on all Sundays),
        '1-0': (number of checkins from 01:00 to 02:00 on all Sundays),
        ...
        '14-4': (number of checkins from 14:00 to 15:00 on all Thursdays),
        ...
        '23-6': (number of checkins from 23:00 to 00:00 on all Saturdays)
    }, # if there was no checkin for a hour-day block it will not be in the dict
}
```

## Create table script

```sql
ADD JAR /home/training/Desktop/json-serde-1.3-jar-with-dependencies.jar;
DROP TABLE IF EXISTS checkins;
CREATE EXTERNAL TABLE IF NOT EXISTS checkins(
 	type STRING,
	business_id STRING,
	checkin_info MAP<STRING,INT>)
    COMMENT 'Data about checkins'
    ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
WITH SERDEPROPERTIES ("dots.in.keys" = "true" )
STORED AS TEXTFILE;
LOAD DATA INPATH '/user/training/yelp_academic_dataset_checkin.json' overwrite INTO TABLE checkins;
SELECT * FROM checkins limit 5;
```