#Back End
we used flask and flask-alchemy to set up the backend with a local database. The a package flask structure which involves having the application run in root, with an app folder that contains templates and static files for our project. The app folder also contains our __init__.py as well as basic configurations which involve setting up a connection to our database. We have two way of running out flask application, the first being python run.py and the second is with a bash script that uses the built in 'flask run' functionality. This bash script also gives us debugging info. This flask application will run on our Amazon Web Services instance. If at any point our database models change we are requires to run a python script called db_create.py which reinitialized the models into the database.

#Flask
Flask is a popular web framework implemented in python. It runs the application, routes urls, renders templates, and runs the API. 

##URL Routing
Flask is responsible for parsing incoming requests and returning the appropriate results. The application logic has two main branches that it chooses from. If the URL is `/api` it routes it to the part of the application that handles API calls, else it routes it to the part of application that renders templates.

##Template Rendering
Flask handles the rendering of template pages into html pages that are returned to users. It uses a templating system called Jinja2. Jinja allows Flask to dynamically generate web pages with some basic control flow and python data structures. It does this by taking a template html file and providing developers the ability to insert tags that are replaced with the appropriate data whenever the actual html is generated. This makes it possible to generate a web page that has a table that is produced using data from a dictionary from a function that is run by Flask.

##API Calls
Flask processes all API calls and returns the appropriate responses. It does this by taking the URL, parsing it, and calling one of several functions. Each function takes the arguments given through the API call and uses those to query the database using a Flask extension called Flask SQLAlchemy. Once the function has queried the database and gotten the results back, it then translates them to the JSON format specified by our API and returns that to the user.

###Flask SQLAlchemy
This is a Flask extension that interacts with our PostgreSQL database. It allows us to model the database as Python objects and not have to interact with it through SQL. This greatly simplifies database interactions and allows for easy translation from database query results and JSON formatted results.

