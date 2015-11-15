Download SQLite from the official website
execute the 'sql.py' file to connect to database.

The command line to access the database is:<br>
<p>
$ cd flask-blog &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp; &nbsp;&nbsp; #This is direct to the flask-blog folder <br>

$ source venv/bin/activate &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;              #Activate the virtual environment <br>

$ python sql.py&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp; &nbsp; &nbsp;#Execute the sql python file <br>

$ sqlite3 sample.db &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; #Go to the "sample" database <br>

sqlite3>select * from entry &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;            #Select all the data in the "entry" table <br>

sqlite3> .exit &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp;  #Exit from the sqlite command line <br>
</p>