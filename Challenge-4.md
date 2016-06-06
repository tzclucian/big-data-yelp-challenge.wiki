# In which state are Yelpers sticklers for service quality?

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

| State | AZ | BW | CA | EDH | IL | KHL | MA | MLN | MN | NC | NV | ON | PA | QC | SC | WI |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #Reviews | 7976 | 6 | 3 | 366 | 182 | 1 | 1 | 47 | 3 | 1356 | 10032 | 93 | 1190 | 869 | 63 | 581 |

