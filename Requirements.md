## **Project Requirement Specifications**
### **1. Project Aim**
A web link that will be used to place an order for booking a slot of chemical. After placing the order the confirmation mail will be sent to the supervisor who is going to confirm the order whether to accept or reject it. The slot will have three states **:**  _free_,  _awaiting_  and  _booked_. If the supervisor accepts the order the slot will be  _booked_  for the corresponding user instantly if it was in  _free_  state otherwise will move to the  _awaiting_  state. User will have to make the payment to do so. Hence if user belongs to academic industry, he will be charged less otherwise will be charged high.

***
### **2. Input Data**
* Name
* Personal e-mail ID
* Institute name
* Supervisor name
* Supervisor e-mail ID
* Sector (Academic or industrial)
* Payment type.

***
### **3. Action Requirement**
1. Send a confirmation link to supervisor corresponding to each order.
1. Wait for his confirmation.
1. If he confirms, check the state of respective chemical slot (_free_, _awaiting_ or _booked_)
1. If state is _free_ then move it to the _booked_ state otherwise put it in _awaiting_ state.
1. Ask the user for payment and check for his/her sector type (academic or industrial).
1. If he/she belongs to academic sector then get him paid less otherwise high.
***
