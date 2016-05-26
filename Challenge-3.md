# How late do people within different states eat compared to others?

## Total number of checkins per state

| State |AL | AR | AZ | BW | CA | EDH | ELN | FIF | IL | KHL | MLN | NC | NM | NV | ON | PA | QC | RP | SC | SCB | TX | WI | UNKNOWN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Total Checkins | 1 | 1 | 22649 | 180 | 1 | 1758 | 2 | 3 | 448 | 1 | 107 | 4806 | 1 | 16516 | 350 | 2789 | 3792 | 1 | 194 | 1 | 2 | 1965 | 1 |
| 21:00 PM to 5:00 AM | 0 | 0 | 7927 | 0 | 0 | 671 | 0 | 0 | 0 | 0 | 0 | 4390 | 0 | 137582 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Total checkins
```sql
SELECT b.state, COUNT(*) 
FROM checkins c
JOIN business b
ON c.business_id = b.business_id
GROUP BY b.state;
```

## 21:00 PM to 05:00 AM checkins
```sql
SELECT b.state, SUM(c.checkin_info['21-0'] + c.checkin_info['22-0'] + c.checkin_info['23-0'] + c.checkin_info['0-0'] + c.checkin_info['1-0'] + c.checkin_info['2-0'] + c.checkin_info['3-0'] + c.checkin_info['4-0'] + c.checkin_info['21-1'] + c.checkin_info['22-1'] + c.checkin_info['23-1'] + c.checkin_info['0-1'] + c.checkin_info['1-1'] + c.checkin_info['2-1'] + c.checkin_info['3-1'] + c.checkin_info['4-1'] + c.checkin_info['21-2'] + c.checkin_info['22-2'] + c.checkin_info['23-2'] + c.checkin_info['0-2'] + c.checkin_info['1-2'] + c.checkin_info['2-2'] + c.checkin_info['3-2'] + c.checkin_info['4-2'] + c.checkin_info['21-3'] + c.checkin_info['22-3'] + c.checkin_info['23-3'] + c.checkin_info['0-3'] + c.checkin_info['1-3'] + c.checkin_info['2-3'] + c.checkin_info['3-3'] + c.checkin_info['4-3'] + c.checkin_info['21-4'] + c.checkin_info['22-4'] + c.checkin_info['23-4'] + c.checkin_info['0-4'] + c.checkin_info['1-4'] + c.checkin_info['2-4'] + c.checkin_info['3-4'] + c.checkin_info['4-4'] + c.checkin_info['21-5'] + checkin_info['22-0'] + checkin_info['23-0'] + checkin_info['0-0'] + checkin_info['1-5'] + c.checkin_info['2-5'] + c.checkin_info['3-5'] + c.checkin_info['4-5'] + c.checkin_info['21-6'] + c.checkin_info['22-6'] + c.checkin_info['23-6'] + c.checkin_info['0-6'] + c.checkin_info['1-6'] + c.checkin_info['2-6'] + c.checkin_info['3-6'] + c.checkin_info['4-6']) 
FROM checkins c
JOIN business b
ON c.business_id = b.business_id
GROUP BY b.state;
```