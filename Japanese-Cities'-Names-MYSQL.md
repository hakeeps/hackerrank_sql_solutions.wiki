# Challenge: 

Query the names of all the Japanese cities in the CITY table. The COUNTRYCODE for Japan is JPN.

# Solution: 

`SELECT 
name
FROM 
city 
WHERE 
countrycode = 'JPN';`

# Explanation: 

Here, the solution is almost identical to the one for Japanese cities' attributes: 

`SELECT 
*
FROM 
city 
WHERE 
countrycode = 'JPN';`

Instead of wanting all the columns (*) though, we just want the NAME column. As a result, we need to delete * and add NAME under SELECT. 