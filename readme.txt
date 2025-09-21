#Install virtualenv
pip3 install virtualenv

#Create a virtualenv
virtual env

#activate your environment
.\env\Scripts\activate.bat

Now everything we instll will be contained in this environment and not anywhere globally in our system.

#Instal flask and flask-sqlalchemy packages
pip3 install flask flask-sqlalchemy

#Create an app.py file in this folder and add your code.

#Run the application in terminal type the below cmmand
python3 app.py

#code 1
from flask import Flask, render_template

#Setup the application
app = Flask(__name__)

#Create index route so that when the app runs it doesn't show 404 page not found.
@app.route('/')
def index():
    return "Hello World!"

if __name__ == "__main__":
    #triggers app run; debug=True wll print errors if any on the page
    app.run(debug=True)

#####code 2 ###########
The render_template will take the master html file ,i.e., index.html file which will contain the skeleton of what each page is going to look like and we inherit that in each other page so that data redundancy is reduced. Writing the boiler plate code in not required.

Jinja: templating engine for python
-> used to dynamically add document title in different pages. It is added in the base.html.
->Creates block in the template and this is where we are going to add our code in all of the other pages that inerit this template.

#
from flask import Flask, render_template, url_for

#Setup the application
app = Flask(__name__)

#Create index route so that when the app runs it doesn't show 404 page not found.
@app.route('/')
def index():
    return render_template('index.html')

if __name__ == "__main__":
    #triggers app run; debug=True wll print errors if any on the page
    app.run(debug=True)

#base.html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- links the css file to this html template -->
    <!-- the url_for stateent in braces is Jinja 2 syntax for strings -->
    <link rel="stylesheet" href="{{ url_for('static', filename='css/main.css') }}">
    {% block head %}{% endblock %}
</head>

<body>
    {% block body %}{% endblock %}
</body>

</html>

#index.html
{% extends 'base.html' %}

{% block head %}

{% endblock %}

{% block body %}
<h1>Template body</h1>
{% endblock %}

#############Code 3: to add database #############
1.Setup the database: do in terminal
#activate the environment
.\env\Scripts\activate.bat
#Start an python3 interactive shell
py
#Now in this shell, you'll perform the following operations
from app import db
#Create a database
db.create_all()

#Creating template in html
