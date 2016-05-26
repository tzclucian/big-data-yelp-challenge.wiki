# Do people from Nevada tend to eat out late compared to the people in Texas and Philadelphia?

## Total number of checkins per state

| State |AL | AR | AZ | BW | CA | EDH | ELN | FIF | IL | KHL | MLN | NC | NM | NV | ON | PA | QC | RP | SC | SCB | TX | WI | UNKNOWN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Total Checkins | 1 | 1 | 22649 | 180 | 1 | 1758 | 2 | 3 | 448 | 1 | 107 | 4806 | 1 | 16516 | 350 | 2789 | 3792 | 1 | 194 | 1 | 2 | 1965 | 1 |


```sql
SELECT b.state, COUNT(*) 
FROM checkins c
JOIN business b
ON c.business_id = b.business_id
GROUP BY b.state;
```