# In which state are Yelpers sticklers for service quality?

```sql
ADD JAR /home/training/Desktop/json-serde-1.3-jar-with-dependencies.jar;
SELECT b.state, count(r.user_id)
FROM business b
JOIN reviews r
ON b.business_id = r.business_id
WHERE instr(r.text, 'quality') != 0 
GROUP BY b.state; 
```
|State AZ | BW | CA | EDH | IL | KHL | MA | MLN | MN | NC | NV | ON | PA | QC | SC | WI|
