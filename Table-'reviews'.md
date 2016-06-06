# reviews

## Structure
```javascript
{
    'type': 'review',
    'business_id': (encrypted business id),
    'user_id': (encrypted user id),
    'stars': (star rating, rounded to half-stars),
    'text': (review text),
    'date': (date, formatted like '2012-03-14'),
    'votes': {(vote type): (count)},
}
```
## Create table script
```sql
ADD JAR /home/training/Desktop/json-serde-1.3-jar-with-dependencies.jar;
DROP TABLE IF EXISTS reviews;
CREATE EXTERNAL TABLE IF NOT EXISTS reviews(
    type STRING,
    business_id STRING,
    user_id STRING,
    stars FLOAT,
    text STRING,
    votes MAP<STRING, INT>)
    COMMENT 'Data about reviews'
    ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
STORED AS TEXTFILE;
LOAD DATA INPATH '/user/training/yelp_academic_dataset_review_test.json' overwrite INTO TABLE reviews;
```