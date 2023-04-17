# Challenge: 

Query all attributes of every Japanese city in the CITY table. The COUNTRYCODE for Japan is JPN.

# Solution: 

`SELECT 
* 
FROM 
city 
WHERE 
countrycode = 'JPN';`

# Explanation:

For this challenge, we want SQL to give us all the columns (*) from the city table for japanese cities. 

We can specifcy japanese cities using the countrycode field: 

`countrycode = 'JPN'`

Note: As countrycode is a VARCHAR data type, don't forget to add apostrophes around JPN. 
