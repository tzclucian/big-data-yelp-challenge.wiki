# How are people from different states reviewing the same businesses?

From the previous challenges, we already have imported reviews and businesses, so we have the data we need in Hive.

We write a query to recover all the businesses that have locations (and reviews!) in more than 1 state, and the average rating for these businesses per state. The query receives the state as a parameter, so we can use a bash script to get this data for each state for easier grouping in a spreadsheed.

```sql
ADD JAR /home/training/Desktop/json-serde-1.3-jar-with-dependencies.jar;
SELECT b.name, b.state, AVG(r.stars)
FROM business b
JOIN reviews r
ON b.business_id = r.business_id
JOIN
	(SELECT s.name, count(*)
	FROM 	(SELECT ib.name, ib.state, count(*)
		FROM business ib
		JOIN reviews ir
		ON ib.business_id = ir.business_id
		GROUP BY ib.name, ib.state) s
	GROUP BY s.name
	HAVING COUNT(*) > 1) t
ON b.name = t.name
WHERE b.state = '${hiveconf:STATE}'
GROUP BY b.name, b.state
ORDER BY name;
```

Now we run the following script to split the data by state:

```shell
#!/bin/sh

for state in AZ AR AL BW CA EDH ELN FIF IL KHL MLN NC NM NV ON PA QC RP SC SCB TX WI; do
    hive -hiveconf STATE=$state -f challenge5.hql > "challenge5_$state.csv"
done
```

### Chart
![Chart](https://raw.githubusercontent.com/tzclucian/big-data-yelp-challenge/master/challenge5/chart5.png)