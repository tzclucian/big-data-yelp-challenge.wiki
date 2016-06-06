# business
## Structure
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

## Create table script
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