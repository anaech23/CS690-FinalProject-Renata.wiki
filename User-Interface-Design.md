### Main Menu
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
### Creating An Appointment
```text
  CREATE NEW APPOINTMENT [OPTION 1]
  ______________________________________________________

  Client ID or Name    : Johnny Cash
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
  New row successfully created in Appointments Table (isConfirmed == True).
  [System Performance: Validation completed in 0.45s]
 
  > Press [Enter] to return to Main Menu 
```
### Deposit Verification/Confirmation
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
  Appointment status successfully updated to Confirmed (isConfirmed == True).
 
  > Press [Enter] to return to Main Menu 
```
### Recording a Deposit
```text
  RECORD/LOG CLIENT DEPOSIT [OPTION 4]
  ______________________________________________________

  Enter Client Name or ID : Ana Ech
  Enter Deposit Amount ($) : 100.00
  ------------------------------------------------------
  System Action: Processing Gateway Transaction...
  ------------------------------------------------------
  STATUS: Deposit Successfully Added!
  New transaction entry written to Payments Table.
 
  > Press [Enter] to return to Main Menu
```
### Adding Artist Leave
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
### Generating Revenue Report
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
### Exiting the Application
```text
  EXITING SYSTEM [OPTION 8]
  ______________________________________________________

  Thank you for using the Harlow Street Tattoo Management System.
  [Console application terminated]
```