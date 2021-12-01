# Problem Description
It is necessary to develop an information system (IS) for the taxi dispatch service. The system must contain information about the cars indicated in the taxi company and orders made by the cars. 

# Functional Requirements
The dispatcher (user) must be able to:
-	Create, modify, delete, view orders. Each order must contain the following information:
    -	A order's date/time;
    -	A order's completion date/time;
    -	A customer information (full name, phone number);
    -	An address and GPS coordinates of dispatch;
    -	A destination address and GPS coordinates;
    -	A car;
    -	An order status (pending, in progress, completed). 
-	Create, modify, delete, view vehicle data:
    -	A car's registration number;
    -	A car model;
    -	A driver full name.

## Main Business flows:
-	A just created order is become in "pending" state. The transition from "pending" state is possible only to the "in progress" state and only if a car serving this order is specified. An order can go to the "completed" state only from the "in progress" state and when the order's completion date/time is specified.
-	The mandatory fields for an order are: date/time of order, customer information, address and GPS coordinates of dispatch, address and GPS coordinates of destination.
-	The mandatory field for a car is: registration number.
