# In which state are Yelpers sticklers for service quality?

We need to import review data from the 2GB JSON provided by Yelp. Due to VM resource limitations, we will use a 300MB chunk of this JSON. This Hive script will import the needed data:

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

First, we find out how many reviews we have for each state, using the following query:

```sql 
ADD JAR /home/training/Desktop/json-serde-1.3-jar-with-dependencies.jar;
SELECT b.state, count(r.user_id)
FROM business b
JOIN reviews r
ON b.business_id = r.business_id
GROUP BY b.state; 
```

We get:

| State | AZ | BW | CA | EDH | ELN | FIF | IL | KHL | MA | MLN | MN | NC | NV | NW | ON | PA | QC | SC | WI | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #Reviews | 153430 | 1162 | 34 | 3774 | 5 | 3 | 2295 | 6 | 3 | 603 | 4 | 26091 | 168965 | 2 | 1187 | 18178 | 15061 | 1036 | 8161 |



We use this query to get the number of reviews that contain the word 'quality' in each state.

```sql
ADD JAR /home/training/Desktop/json-serde-1.3-jar-with-dependencies.jar;
SELECT b.state, count(r.user_id)
FROM business b
JOIN reviews r
ON b.business_id = r.business_id
WHERE instr(r.text, 'quality') != 0 
GROUP BY b.state; 
```

And we obtain the following results:

| State | AZ | BW | CA | EDH | ELN | FIF | IL | KHL | MA | MLN | MN | NC | NV | NW | ON | PA | QC | SC | WI |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #Reviews | 7976 | 6 | 3 | 366 | 0 | 0 | 182 | 1 | 1 | 47 | 3 | 1356 | 10032 | 0 | 93 | 1190 | 869 | 63 | 581 |

Considering the amount of reviews 'about quality' in regards to the total amount of reviews in a state, we can extract the following statistic, that shows how many reviews are 'about quality', in percentages.

| State | AZ | BW | CA | EDH | ELN | FIF | IL | KHL | MA | MLN | MN | NC | NV | NW | ON | PA | QC | SC | WI |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5.20% | 0.52% | 8.82% | 9.70% | 0.00% | 0.00% | 7.93% | 16.67% | 33.33% | 7.79% | 75.00% | 5.20% | 5.94% | 0.00% | 7.83% | 6.55% | 5.77% | 6.08% | 7.12% | 

Let's eliminate the states with less than 100 total reviews and put the data together:

| State | AZ | BW | EDH | IL | MLN | NC | NV | ON | PA | QC | SC | WI | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #reviews | 153430 | 1162 | 3774 | 2295 | 603 | 26091 | 168965 | 1187 | 18178 | 15061 | 1036 | 8161 | 
| #quality | 7976 | 6 | 366 | 182 | 47 | 1356 | 10032 | 93 | 1190 | 869 | 63 | 581 |
| % | 5.20% | 0.52% | 9.70% | 7.93% | 7.79% | 5.20% | 5.94% | 7.83% | 6.55% | 5.77% | 6.08% | 7.12% |

We can conclude, that Yelpers most concerned with 'quality' are from Illinois, USA and the least concerned from Baden-Württemberg, Germany.

![Quality / Total reviews](https://raw.githubusercontent.com/tzclucian/big-data-yelp-challenge/master/challenge4/chart_1.png)

![% of quality reviews](https://raw.githubusercontent.com/tzclucian/big-data-yelp-challenge/master/challenge4/chart_2.png)

