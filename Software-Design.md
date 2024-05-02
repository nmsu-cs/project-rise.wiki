# UML Diagram


![Lets Hang Out](https://github.com/nmsu-cs/project-rise/assets/111486632/49eb483f-5e48-4913-8517-6d6d46e8ead2)

## Design, Processes, and Implementation

    This web app was developed using flask, flask login, and sqlalchemy. The only classes that our team had to write were all of the ones in the models.py file and these classes aren't really used by us but are passed to sqlalchemy to generate and instance for each class model and then stored to the database. Flask makes it simple to handle POST requests and create/load objects to and from the database. This is done all in the Server Side code (auth.py and views.py). The server side code also handles what html pages to load as well. Bootstrap was used so there is little use of CSS, most of which is written in the HTML files.

The UML diagram includes a slight description of what is done when certain POST requests are called and what model object is created.