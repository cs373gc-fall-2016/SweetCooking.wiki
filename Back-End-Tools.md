#Flask
Flask is a popular web framework implemented in python. It runs the application, routes urls, renders templates, and runs the API. 

###URL Routing
Flask is responsible for parsing incoming requests and returning the appropriate results. The application logic has two main branches that it chooses from. If the URL is `/api` it routes it to the part of the application that handles API calls, else it routes it to the part of application that renders templates.

###Template Rendering
Flask handles the rendering of template pages into html pages that are returned to users. It uses a templating system called Jinja2. Jinja allows Flask to dynamically generate web pages with some basic control flow and python data structures. It does this by taking a template html file and providing developers the ability to insert tags that are replaced with the appropriate data whenever the actual html is generated. This makes it possible to generate a web page that has a table that is produced using data from a dictionary from a function that is run by Flask.

###API Calls
Flask processes all API calls and returns the appropriate responses. It does this by taking the URL, parsing it, and calling one of several functions. Each function takes the arguments given through the API call and uses those to query the database using a Flask extension called Flask SQLAlchemy. Once the function has queried the database and gotten the results back, it then translates them to the JSON format specified by our API and returns that to the user.

###Flask SQLAlchemy
This is a Flask extension that interacts with our PostgreSQL database. It allows us to model the database as Python objects and not have to interact with it through SQL. This greatly simplifies database interactions and allows for easy translation from database query results and JSON formatted results.

#PostgreSQL
PostgreSQL is a popular, open source object-relational database system. It has a strong reputation for reliability, data integrity, and correctness.

###PostgreSQL Implementation
We have PostgreSQL version 9.5 installed and running on our AWS linux server. To do this we ran the  apt-get install postgresql-9.5 command. Their site asks you to run it with version 9.4 but that library is out of date and will not install. After installation, we populate our database and run it using the 'sudo systemctl postgresql.service' command.
Our backend flask application now points to this database system. This is done with the SQLALCHEMY_DATABASE_URI = 'postgresql:///app' command. This allows us to make database calls and retrieve the correct data from our database system. None of the data residing in the database is meant to be changed once it is populated. It is only meant to be used to access data.