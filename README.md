# sql_murder_mystery
Completing the SQL Murder Mystery Challenge by Knight Lab

## :movie_camera: YouTube Walkthrough

<a href='https://youtu.be/w8DSLB8Wa2o'>
  <img src='https://github.com/wjsutton/sql_murder_mystery/blob/main/youtube_thumb.png?raw=true' width='80%' >
</a>

## :scroll: Solution Script

### 1. Find Information about Witnesses in crime_scene_report table
```
-- Jan.15, 2018​ and that it took place in ​SQL City
SELECT *
FROM crime_scene_report
WHERE type = 'murder'
	AND city = 'SQL City'
	AND date = '20180115'
ORDER BY date asc;
```
  
### 2. Find details about the witnesses in person table 
```
-- The first witness lives at the last house on "Northwestern Dr". 

SELECT name
	, address_number
	, address_street_name
FROM person
WHERE address_street_name = 'Northwestern Dr'
	and address_number = 4919
ORDER BY address_number desc;

-- The second witness, named Annabel, lives somewhere on "Franklin Ave".
SELECT *
FROM person
WHERE name LIKE '%Annabel%'
	AND address_street_name = 'Franklin Ave'
ORDER BY address_number desc;
```


### 3. Lookup Witnesses in interview table
```
– first witness
SELECT *
	FROM interview
WHERE person_id = '14887';

— second interview
SELECT *
	FROM interview
WHERE person_id = '16371';
```

### 4. Using details from interview table find the killer
```
-- "Get Fit Now Gym" bag started with "48Z" gold member
-- car with a plate that included "H42W"
-- my gym last week on January the 9th
--annabel
SELECT *
FROM get_fit_now_check_in
WHERE check_in_date = '20180109';

– morty
SELECT *
FROM get_fit_now_check_in
WHERE membership_id LIKE '48Z%';

SELECT *
FROM drivers_license
WHERE plate_number LIKE '%H42W%';
           
SELECT *
FROM drivers_license d
INNER JOIN
WHERE d.plate_number LIKE '%H42W%';

-- Finding the killer
SELECT p.*,d.*,p.*
FROM drivers_license d
INNER JOIN person p
	ON d.id = p.license_id
LEFT JOIN get_fit_now_member as g
	ON p.id = g.person_id
WHERE d.plate_number LIKE '%H42W%'
	AND g.membership_status = 'gold';
```

### 5. Lookup killer's interview
```
– Interview of murderer transcript: 
select *
from interview
where person_id = '67318';
```
  
### 6. Find the mastermind
```
-- hired by a woman with a lot of money
-- around 5'5" (65") or 5'7" (67"), red hair, drives a Tesla Model S
-- attended the SQL Symphony Concert 3 times in December 2017

select d.gender, d.hair_color, d.car_make, d.car_model, p.name
from drivers_license d
Inner Join person p
	on d.id = p.license_id
JOIN facebook_event_checkin f
	on p.id = f.person_id
where d.gender = 'female'
	AND d.hair_color = 'red'
	AND d.car_make = 'Tesla'
	AND d.car_model = 'Model S'
	AND event_name = 'SQL Symphony Concert';
and gender = 'female';
```
