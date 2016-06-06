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

AZ	7976
BW	6
CA	3
EDH	366
IL	182
KHL	1
MA	1
MLN	47
MN	3
NC	1356
NV	10032
ON	93
PA	1190
QC	869
SC	63
WI	581