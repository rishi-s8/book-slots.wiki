## **Project Requirement Specifications**
### **1. Project Aim**
A web application that will be used to place an order for booking a service from the C4DFED Lab. The users need to register with the following data:
* Name
* Official E-Mail ID
* Account Type (Institute / Academic / Others)
* Password

The slot will have three states **:**  _Accepted_,  _Awaited_, and  _Rejected_. Each service will have an associated cost, based on the account type of the user. On choosing a slot, the user needs to enter the following details:
* From DateTime
* To DateTime
* Supervisor name
* Supervisor e-mail ID


On completion, the slot is moved to _Awaited_. The administrator account needs to accept the booking from their dashboard, thus moving it to either _Accepted_ or _Rejected_. He can also **_Reschedule_** the service to an alternate timing.
- Admin should be able to view user history for any user. A calendar to view the confirmed bookings.
- Users can check their request status on their profile page, and confirm the booking in case of rescheduling.

The application should send confirmation mail to the supervisor and user on each change to the booking.

***
### **2. Out of Scope**
1. Implementation of a payment portal. (Netbanking, Cards, etc.)
***
