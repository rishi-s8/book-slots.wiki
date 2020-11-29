# User Booking Platform for C4DFED IIT Mandi

Welcome to the booking application, [book-slots](https://github.com/rishi-s8/book-slots/), designed for C4DFED IIT Mandi. This document will walk you through the application user interface, assuming you have already installed the software following the instructions as described in the [Installation Guide](https://github.com/rishi-s8/book-slots/wiki/Installation-Guide). Since many functionalities might differ, we divide this into 2 main parts: 
- `USER MODE`  
- `ADMIN MODE`

## 1. USER MODE
### 1.1 Intended Audience
Meant for the users who wish to book the services of the lab at nominal charges. 

### 1.2 Getting Started
Once you have the application running, this is the first page you'd see the `Home` page with a navbar as below:
![Home Page](https://github.com/rishi-s8/book-slots/blob/main/static/ss/home.png)
#### 1.2.1 Login
If you are an existing user, click on `login` on the top right and proceed to enter your registered username (email ID) and password, and click on `submit`.
#### 1.2.2 Register
For a new user, click on `register` to create a new account. This will lead you to the registration form, where you also get an option to choose an account type: `Institute`, `Academic` & `other`. Fill in the requested details and click on submit. [Note that only one account would be accepted for one email ID, in order to avoid flooding.]

![Registration Form](https://github.com/rishi-s8/book-slots/blob/main/static/ss/register.png)

Once registered, you can log in to access the `dashboard`.

### 1.3 Dashboard
This is an option available on the top navigation bar. On clicking here, you would see a list of equipment along with their specifications, which can be booked for use as per the availability. The charges associated with a service are mentioned on its respective booking page. In order to book a particular service, simply click on it. This would lead you to a form to send the booking request mentioning your supervisor details and a preferred time slot. [Booking is confirmed **only** when an administrator approves it].

![Booking Form](https://github.com/rishi-s8/book-slots/blob/main/static/ss/booking.png)

### 1.4 Calendar
For choosing a preferred time slot, you might refer to the bookings `calendar` which is available on the navbar, left side. Choosing a slot that is not already booked for that service, would increase the chances of your request being approved.

### 1.5 Profile
Again present in the right portion of the navigation bar, a `Profile` button can be used to view your profile, this displays all your previous bookings, the status of your pending requests and payments.
#### 1.5.1 Requests
Once you send a request, it stays in the `awaited` state until an administrator approves it. Other possible Request Status: 
- `Rejected`: Request rejected
- `Accepted`: Confirmed. [Your request is added to the calendar.]
- `Rescheduled [Accept/Reject]`: Now, the administrator who is handling your request might reschedule it, according to the availability, deviating from your preferred timings. In that case, you have an option to accept or reject the rescheduled request, as shown in the below screenshot. Your request would be canceled once you choose the `reject` option. 
#### 1.5.2 Payments
Here, the user can also check the `outstanding amount` and `Payment Status` for each of his bookings.
![Profile](https://github.com/rishi-s8/book-slots/blob/main/static/ss/profile.png)

## 2. ADMIN MODE
### 2.1 Intended Audience 
This section is meant for the authoritative people who manage the lending of the services from the C4DFED Lab. The administrator has complete access to all the user's features described above, along with some additional privileges which are mentioned as follows:

### 2.2 Users 
The navigation bar for an admin account has a few additional buttons. One of them is `users`, which is only visible to the admin. This is used to view the user histories of any of the registered users. Here, the admin has an option to mark a request as `paid`.

![History](https://github.com/rishi-s8/book-slots/blob/main/static/ss/history.png)

### 2.3 Calendar
This is the same calendar that the users see, the only difference being that the admin can also see **who** has booked.

### 2.4 Awaiting Requests
This tab is used to see the requests which are pending approval, clicking on the `update` button corresponding to a request, will read the admin to a page where he can change the status of the request.
![Awaiting Request](https://github.com/rishi-s8/book-slots/blob/main/static/ss/request.png)

## Confirmation Mails
A confirmation mail is sent to the user's registered email ID as well as his supervisor's email ID, whenever either of the following events occurs:
- User sends a new booking request. 
- Admin updates the request status.
- User accepts a reschedule if there is any.

Here's an example mail sent when the booking is `accepted`.
<p float="left">
  <img src="https://github.com/rishi-s8/book-slots/blob/main/static/ss/mail-user.jpeg" alt="Sample Mail - User" width="20%" />&emsp;&emsp;
  <img src="https://github.com/rishi-s8/book-slots/blob/main/static/ss/mail-supervisor.jpeg" alt="Sample Mail - Supervisor" width="20%" />
</p>


For any further queries, please create an issue on the Github repository.
