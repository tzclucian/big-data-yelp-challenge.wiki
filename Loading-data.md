# The general structure of the input data we are given

We tried loading data using the standard method proposed here: [json_to_csv_converter.py](https://github.com/Yelp/dataset-examples) but the script fails to output a valid csv.

The first problem we encountered was the fact that on some columns there were collections and when loading into Hive, a conflict between the commas between fields and collection items appeared.

To solve this we edited the provided script to generate a different delimiter for the fields: `|`

We solved this, but another issue appeared regarding `"`:
* `u` before any string within the collections (because of the python script)
* `"`s badly managed and kept by the python script (e.g. the `"` for the `full_address` field was not closing)


Keeping in mind all this problems we decided to load data using a JSON serde: [rcongiu/Hive-JSON-Serde](https://github.com/rcongiu/Hive-JSON-Serde).

By using this we have successfully managed to load the data into hive. (simple fields - direct fields from the root of the JSON)
The next step was to load nested fields but unfornately the 1.3.8 provided is not compatible with the VM so we will solve this by storing `maps` within all the columns where we have nested fields.

We will upload the creation scripts `.hql` for each table.

## business
### Structure
```js
{
    'type': 'business',
    'business_id': (encrypted business id),
    'name': (business name),
    'neighborhoods': [(hood names)],
    'full_address': (localized address),
    'city': (city),
    'state': (state),
    'latitude': latitude,
    'longitude': longitude,
    'stars': (star rating, rounded to half-stars),
    'review_count': review count,
    'categories': [(localized category names)]
    'open': True / False (corresponds to closed, not business hours),
    'hours': {
        (day_of_week): {
            'open': (HH:MM),
            'close': (HH:MM)
        },
        ...
    },
    'attributes': {
        (attribute_name): (attribute_value),
        ...
    },
}
```

### Create table script
```sql
ADD JAR /home/training/Desktop/json-serde-1.3-jar-with-dependencies.jar;
DROP TABLE IF EXISTS business;
CREATE EXTERNAL TABLE IF NOT EXISTS business(
 	type STRING,
	business_id STRING,
	name STRING,
	neighborhoods ARRAY<STRING>,
	full_address STRING,
	city STRING,
	state STRING,
	latitude STRING,
	longitude STRING,
	stars FLOAT,
	review_count INT,
	categories ARRAY<STRING>,
	open BOOLEAN,
	hours MAP<STRING,MAP<STRING,STRING>>,
	attributes STRUCT<Parking<MAP<STRING, BOOLEAN>>>)
    COMMENT 'Data about businesses'
    ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
WITH SERDEPROPERTIES ("dots.in.keys" = "true" )
STORED AS TEXTFILE;
LOAD DATA INPATH '/user/training/yelp_academic_dataset_business.json' overwrite INTO TABLE business;
SELECT * FROM business limit 5;
```