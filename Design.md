## Domain Model
<img width="705" height="432" alt="image" src="https://github.com/user-attachments/assets/d9662414-2440-4ee3-84fe-3110ff8e48ca" />

***
## Activity Diagrams
UC‐1: Deposit Management (Record & Verify Payments)
* System shall allow staff to retrieve and verify whether an appointment has a valid deposit before confirmation
* System shall allow staff to record a deposit against a specific appointment

<img width="1051" height="662" alt="image" src="https://github.com/user-attachments/assets/db840cfd-b7be-4a09-b2e7-ed68921bc817" />

***

UC‐2: Client History & Follow‐up Session Tracking
* System shall allow follow-up appointments to be linked to an existing completed session
* System shall display a full timeline of a client’s appointments, including original and follow-up sessions
<img width="634" height="699" alt="image" src="https://github.com/user-attachments/assets/82791c3f-cd98-4592-b982-71d2fd8d9bee" />

***
UC‐3: Artist Scheduling & Availability Control
* System shall store and display each artist’s schedule of booked sessions
* System shall prevent overlapping appointments for the same artist at the same date and time
<img width="908" height="632" alt="image" src="https://github.com/user-attachments/assets/ac68abe2-d3c3-4093-a9e3-70219f201aab" />

***
UC‐4:  Studio Reporting & Revenue Calculation
* System shall calculate total revenue based on completed sessions and deposits received for a specified date range
* System shall generate a report showing total bookings, confirmed sessions, deposits collected, and outstanding balances for a selected date range
<img width="514" height="680" alt="image" src="https://github.com/user-attachments/assets/369fdef9-3c92-43f3-b215-71cab157def2" />

***
UC‐5: Manage Client Appointments (Create/View/Confirm)
* System shall allow users to create an appointment with client details, artist assignment, date/time, and session type
* System shall only allow an appointment to be confirmed if it meets all validation rules (e.g., deposit required and artist availability confirmed)
<img width="683" height="703" alt="image" src="https://github.com/user-attachments/assets/e3b8345e-3d59-426b-90f3-bc00501c9a96" />

***
## User Interface Design
Main Menu
```text
  HARLOW STREET TATTOO MANAGEMENT SYSTEM
  ______________________________________________________

  [ APPOINTMENTS & CLIENTS ]
    1. Create New Appointment
    2. Verify Deposit & Confirm Appointment
    3. View Client History & Follow-Ups

  [ PAYMENTS & DEPOSITS ]
    4. Record/Log Client Deposit
    5. Process Final Session Balance Payment

  [ ARTIST MANAGEMENT ]
    6. Record Artist Leave Dates

  [ ADMINISTRATIVE REPORTS * ]
    7. Generate Studio Revenue Report

  [8] Exit System

  > Enter Option [1-8]: 1
```
Creating An Appointment
```text
  CREATE NEW APPOINTMENT [OPTION 1]
  ______________________________________________________

  Client ID or Name    : Ana Ech
  Artist ID            : 104
  Date & Time (24hr)   : 2026-10-15 14:00
  Session Type (Style) : Traditional / Full Sleeve

  ------------------------------------------------------
  Asynchronous Verification Loops:
  * Sending Request Signal... Sent
  * Checking Artist Leave & Availability... OK (No conflicts found)
  * Checking Linked Deposit Confirmation... OK (Deposit verified)
  ------------------------------------------------------

  STATUS: Success! Validation Passed.

  > Press [Enter] to return to Main Menu 
```
Deposit Verification/Confirmation
```text
  VERIFY DEPOSIT & CONFIRM APPOINTMENT [OPTION 2]
  ______________________________________________________

  Enter Target Appointment ID: 7042

  ------------------------------------------------------
  System Validation Query:
  * Fetching Appointment Details... Found (Client: Ana Ech)
  * Scanning Payments Table for Active Deposit... Match Found ($100.00 Receipt #4401)
  * Re-verifying Artist Leave Schedule... No Conflicts
  ------------------------------------------------------

  STATUS: Confirmed!
 
  > Press [Enter] to return to Main Menu 
```
Recording a Deposit
```text
  RECORD/LOG CLIENT DEPOSIT [OPTION 4]
  ______________________________________________________

  Enter Client Name or ID : Ana Ech
  Enter Deposit Amount ($) : 100.00
  ------------------------------------------------------
  System Action: Processing Gateway Transaction...
  ------------------------------------------------------
  STATUS: Deposit Successfully Added!
 
  > Press [Enter] to return to Main Menu
```
Adding Artist Leave
```text
  RECORD ARTIST LEAVE DATES [OPTION 6]
  ______________________________________________________

  Enter Artist ID          : 104 (Artist: Leon)
  Enter Leave Start Date   : 2026-09-27
  Enter Leave End Date     : 2026-09-30
  ------------------------------------------------------
  System System Logic Validation Loop:
  * Scanning current bookings for conflicts... None found.
  ------------------------------------------------------
 
  > Press [Enter] to return to Main Menu
```
Generating Revenue Report
```text
  GENERATING STUDIO REVENUE REPORT [OPTION 7]
  ______________________________________________________

  Enter Report Start Date (YYYY-MM-DD): 2026-01-01
  Enter Report End Date   (YYYY-MM-DD): 2026-06-30

  ------------------------------------------------------
  Live Aggregated Financial Metrics (Date-Range Filtered):
  ------------------------------------------------------
  Total Projected Revenue    : $45,200.00
  Total Payments Collected   : $32,150.00
  Total Outstanding Balances : $13,050.00
  ------------------------------------------------------
 
  [M] Return to Main Menu: M
```
Exiting the Application
```text
  EXITING SYSTEM [OPTION 8]
  ______________________________________________________

  Thank you for using the Harlow Street Tattoo Management System.
  [Console application terminated]
```
***
### Architecture Design
The Harlow Street Tattoo application consists of 4 layers:
* Each layer has one specific job and only talks to the layer directly below it 
* This keeps the code organized, secure, and easy to update
> Note: if we decide to upgrade the system from a text-based console menu to a mobile app, we only need to replace the User Interface layer. The rest of our business logic and database code will remain the same

<img width="1132" height="654" alt="Screenshot 2026-06-25 001221" src="https://github.com/user-attachments/assets/13c6e4dc-3d98-43fb-b040-bd16f34197db" />