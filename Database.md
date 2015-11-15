Download SQLite from the official website
execute the 'sql.py' file to connect to database.

The command line to access the database is:<br>
$ cd flask-blog                         #This is direct to the flask-blog folder <br>
$ source venv/bin/activate              #Activate the virtual environment <br>
$ python sql.py                         #Execute the sql python file <br>
$ sqlite3 sample.db                     #Go to the "sample" database <br>
sqlite3>select * from entry             #Select all the data in the "entry" table <br>