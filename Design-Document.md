# USER BOOKING

|Version   | Date |Description   |
|---|---|---|
|v1.0   | Nov. 9, 2020 | Initial Version  |
|v1.1   | Nov. 23, 2020 | Updated Version  |
|v2.0   | Nov. 24, 2020 | Final Version  |

## **1. Introduction**
### _**1.1 Overview of document**_
This document will contain specifics about the design of our project named **book-slots**. It is a high-level explanation of how the project will function. This document will also serve to explain the technologies used to develop the application, as well as the user's interaction with various features. This document is meant for the users as well as future maintainers of this application.

### _**1.2 Scope of the project**_
We are working on making a booking platform for the [C4DFED Facility @ IIT Mandi](https://c4dfed.com/). A user can make an account by registering and login in to avail of any kind of services.

### _**1.3 Environment**_
The software is based on python (Flask) and MYSQL DBMS. 

### _**1.4 References**_
[1]. [WTForms](https://wtforms.readthedocs.io/en/2.3.x/)<br>
[2]. [MySQL Tutorial](https://www.mysqltutorial.org/)<br>
[3]. [W3.CSS Slideshow](https://www.w3schools.com/w3css/w3css_slideshow.asp)<br>
[4]. [FullCalendar](https://github.com/kkarimi/flask-fullcalendar)

## **2. Detailed Design**
### _**2.1 Database Schema**_
![Relational Diagram](https://github.com/rishi-s8/book-slots/blob/main/static/diagram2.png)

### _**2.2 Flow of Control**_
By default, the Software runs on localhost `127.0.0.1:5000`. The API, `app.py`, that runs the application is written in Python and uses the Flask framework. 
#### Each time we send a request to fetch a particular URL, the API executes the corresponding SQL Queries and renders the mentioned webpage from `templates/` for the user. The user may perform different actions on the webpage that would execute as per the defined functions of the backend, often resulting in adding to or modifying the database `c4dfedBooking`.
- A user starts on the `HOME` page. Here, he has an option to register as a new user or login as an existing user. On registering he is added to the `users` table. Only 1 registration is allowed with an email address in order to avoid duplicate entries by the same user.
- Once logged in, he has access to the list of types of equipment available for booking in the C4DFED Lab. He may choose either of those, go to the booking page and send the booking request, where he can see the charges as well. 
- Now, the booking request is added to the `Bookings` table with the status `Awaited` which is only accessible to an `admin account`. Additionally, the admin can see the history of all the users. 
- Admin can update the request status by clicking on the `Update` button next to each request. Request can be updated to "Accepted" or "Rejected". Additionally, the admin can reschedule the request by suggesting a new time slot.
- The user can see his request status on his profile page.
- Also, a **calendar** has been added to view the booked slots, with the username, time slot, and equipment booked. For privacy concerns, the usernames can only be viewed in admin mode and not in user mode. 

## **3. Getting Started**
1. Install `Mysql`.
2. Install Requirements : `pip3 install -r requirements.txt`.
3. Create database: `mysqladmin -u root create c4dfedBooking`.
4. Import dump : `mysql -u root c4dfedBooking < c4dfedBooking.sql`
5. Run App: `python3 app.py`.
6. Visit `localhost`.

### Note
The API assumes MySQL user root with no password. This can be changed in `app.py` if the MySQL installation on the machine has a password set for root. 

## **4. Next Steps**
- User's Profile should have a Bill record stating the `Paid` and `Due Amount`. [Yashika]