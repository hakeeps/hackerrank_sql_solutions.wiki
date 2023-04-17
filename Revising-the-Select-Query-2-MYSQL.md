# Challenge: 

Query the NAME field for all American cities in the CITY table with populations larger than 120000. The CountryCode for America is USA.

# Solution:

`SELECT 
name 
FROM 
city 
WHERE 
    countrycode = 'USA'
    AND population > 120000;`

# Explanation:

Here, we'll start with the SELECT query structure. 

`SELECT 
FROM 
WHERE `

Now let's add the table we are querying from in the FROM clause. 

`SELECT 
FROM
city 
WHERE `

In this table, we want to find the NAME field. Let's add that under SELECT. 

`SELECT 
name
FROM
city 
WHERE `

Lastly, we only want SQL to give us the NAME field for American cities with populations greater than 120000.

To specify American cities, we'll ask SQL to find cities where countrycode = 'USA'. To specify populations greater than 120000, we'll ask SQL to find cities where population > 120000. Additionally, we want to only find cities that have both of these criteria. So, we'll place an AND operator between them. 

`SELECT 
name 
FROM 
city 
WHERE 
    countrycode = 'USA'
    AND population > 120000;`