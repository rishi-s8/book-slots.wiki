# User Booking Platform for C4DFED IIT Mandi

## 1. Installing and Running MySQL
A running MySQL service is required for the application to work. The steps to install and run MySQL for various operating systems are given at [https://dev.mysql.com/doc/mysql-installation-excerpt/5.7/en/](https://dev.mysql.com/doc/mysql-installation-excerpt/5.7/en/).

Confirm that the MySQL service is running by trying `mysql -u root`. This should open the MySQL prompt.

## 2. Installing Python 3
The steps to install and run Python for various operating systems are given at [https://realpython.com/installing-python/](https://realpython.com/installing-python/).

## 3. Getting the code
There are two ways for obtaining the code.

### 3.1 Cloning the repository
If you have [git](https://git-scm.com/) installed, you can directly clone the repository. 
```bash
git clone https://github.com/rishi-s8/book-slots/
```

### 3.2 Downloading and Extracting zip
The other way is to obtain the zip of the most recent stable release/tag by going to [https://github.com/rishi-s8/book-slots/tags](https://github.com/rishi-s8/book-slots/tags) and extract it.

All the next steps assume that the current directory is the root directory of the code/repository.

## 4. Installing Library Dependencies
All the dependencies have been listed in [requirements.txt](https://github.com/rishi-s8/book-slots/blob/main/requirements.txt) for quick installation.

To install them, run `pip3 install -r requirements.txt`. This downloads the libraries from the internet. This may take a few moments depending on the internet connection.

## 5. Configuration
[config.py](https://github.com/rishi-s8/book-slots/blob/main/config.py) contains hardcoded (default) values of configuration variables. Modify these based on the system. The email username and password are required for working of the application.

The email account should allow "Access to Less Secure Apps" to send email. Refer to [this link](https://stackoverflow.com/questions/10147455/how-to-send-an-email-with-gmail-as-provider-using-python/27515833#27515833).

## 6. Import the SQL dump
We have provided a dummy database for easy creation of the database and the tables in [c4dfedBooking.sql](https://github.com/rishi-s8/book-slots/blob/main/c4dfedBooking.sql). Import the file by running the following command:
```bash
mysqladmin -u <MYSQL USERNAME> -p create c4dfedBooking
mysql -u <MYSQL USERNAME> -p c4dfedBooking < c4dfedBooking.sql
```
Enter your own MySQL username in place of `<MYSQL USERNAME>` (default root). You maybe prompted for password.

## 7. Start the application
```bash
python3 app.py
```
This starts the application. The address and the port (by default [127.0.0.1:5000](127.0.0.1:5000)) is visible in the output of the command. Keep the server running and visit the provided address. You should be able to access the application.

For more details on using the software, please refer to the [User Manual](https://github.com/rishi-s8/book-slots/wiki/User-Manual).
If you encounter errors while setting up the application, refer to the [Troubleshooting Guide](https://github.com/rishi-s8/book-slots/wiki/Troubleshooting-Guide).

