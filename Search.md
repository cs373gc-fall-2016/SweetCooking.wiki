#Searching

##Front End
Users have the option to search across all tables from the main page or individual tables from each table's respective page. The search feature functions by making asynchronous calls back to the server. It parses the results and displays them in a nice user friendly manner. A new call is made each time the user presses a key so results are updated real time as the user enters their query. 

##Back End
On the back end each call is split into two different types of queries. The first query type uses and logic and requires that a match has all the search terms. Only one of these queries is made per request. The second query type uses or logic and only requires matches to have one of the search terms. For each request a database query is made for each term for the or queries.