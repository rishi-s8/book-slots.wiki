# User Booking Platform for C4DFED IIT Mandi

## 1. MySQL dump import failed
This may be because the MySQL version installed may be old and the dump file is not compatible with it. Either upgrade the MySQL version. This [issue](https://github.com/drud/ddev/issues/1902) maybe relevant.

## 2. Application not starting
The application may not start for two of the following reasons:

### 2.1 Python 3 is not installed or configured properly.
The steps to install and run Python for various operating systems are given at [https://realpython.com/installing-python/](https://realpython.com/installing-python/).

### 2.2 Requirements are not installed correctly.
If `pip3 install -r requirements.txt` does not work, try `pip3 install --user -r requirements.txt` or `sudo -H pip3 install --user -r requirements.txt`. 

If the problem still persists, use of [Miniconda](https://conda.io/miniconda.html) or [venv](https://docs.python.org/3/library/venv.html) is recommended.

## 3. Application Crashes or Internal Server Error
There can be multiple reasons for this.

### 3.1 MySQL not configured properly
This can be evident from the server crashing during login, register or other database accesses. Try checking the `config.py` file for the database variables.

### 3.2 MySQL dump not imported
If there are database related issues, refer to [Import the SQL dump](https://github.com/rishi-s8/book-slots/wiki/Installation-Guide#6-import-the-sql-dump) in the Installation Guide.

### 3.3 Email not configured properly
This can be evident from the server crashing during booking or request changes (where the application sends mail). Try checking `config.py` for mail variables. If the problem still persists, your email account may not allow sending emails through scripts. If it is a Google account, enable the "Less Secure App Access". [This issue](https://stackoverflow.com/questions/10147455/how-to-send-an-email-with-gmail-as-provider-using-python/27515833#27515833) may be relevant.

If some problem still persists, create an issue on the Github repository. We will look into it.
For more details on using the software, please refer to the [User Manual](https://github.com/rishi-s8/book-slots/wiki/User-Manual).

