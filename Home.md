# **Welcome to the CS690-FinalProject-Renata wiki!**

### **Scenario: A Day in the Life of Renata**
Morning: 
Renata opens the front desk at Harlow Street Tattoo Studio. A client walks in asking about their deposit from three months ago. 'Let me find your booking,' she says, rifling through a shared notes app that everyone on the team edits differently. The deposit is in there somewhere, but the format is inconsistent and the amount is unclear.

Late Morning: 
Artist Marco finishes a session and asks Renata to note that his client wants a follow-up touch-up in six weeks. She adds it to a calendar, but there's no link between the appointment and the original session. 'If I'm not here that day, nobody will know the context,' she says.

Lunch: 
A client calls to reschedule. Renata pulls up the booking and realizes the artist assigned to it is on leave that week. 'We double-booked him again,' she sighs. Without visibility into each artist's schedule, conflicts go unnoticed until it's too late.

Afternoon: 
The studio owner asks how much revenue came in this week. Renata adds up session prices from memory and scattered notes. 'This is probably close,' she says, handing over a rough figure. There's no reliable way to report on completed sessions, deposits collected, or outstanding balances.

Evening: 
Before locking up, Renata notices a client is listed as booked for tomorrow but their deposit was never collected. Studio policy requires a deposit to hold any appointment. 'We could lose that slot if they don't show,' she says. Right now, nothing stops a booking from being confirmed without payment.


***
### **Business Requirements:**
The purpose of this project is to create a centralized system that allows for scheduling appointments, tracking client deposits, and reporting financial information that will eliminate scheduling errors, time-consuming deposit searches, and provide accurate studio revenue information.

***

### **Use Cases & Functional Requirements:**
1. Deposit Management (Record & Verify Payments)
* [FR-1.1 Verifying Deposit Before Appointment Confirmation](https://github.com/anaech23/CS690-FinalProject-Renata/issues/1)
* [FR-1.2 Record Deposit Amounts](https://github.com/anaech23/CS690-FinalProject-Renata/issues/2)
2. Client History & Follow-up Session Tracking
* [FR-2.1 Select & Link Existing Appointment for Follow-Ups](https://github.com/anaech23/CS690-FinalProject-Renata/issues/3)
* [FR-2.2 Display Past Session Information](https://github.com/anaech23/CS690-FinalProject-Renata/issues/4)
3. Scheduling & Availability Control
* [FR-3.1 Store Artist Leave Dates](https://github.com/anaech23/CS690-FinalProject-Renata/issues/5)
* [FR-3.2 Block Overlapping Appointments on Artist Schedules](https://github.com/anaech23/CS690-FinalProject-Renata/issues/6)
4. Studio Reporting & Revenue Calculation
* [FR-4.1 Calculating Revenue & Total Deposits Received](https://github.com/anaech23/CS690-FinalProject-Renata/issues/7)
* [FR-4.2 Generate Revenue Reports by Date Range](https://github.com/anaech23/CS690-FinalProject-Renata/issues/8)
5. Manage Client Appointments (Create / View / Confirm)
* [FR-5.1 Create an Appointment](https://github.com/anaech23/CS690-FinalProject-Renata/issues/9)
* [FR-5.2 Appointment Validation & Confirmation](https://github.com/anaech23/CS690-FinalProject-Renata/issues/10)

***


### **Non-Functional Requirements:**
**1. Security:**
* Financial reports shall be accessible only to authorized administrative staff, including receptionists designated by the studio owner. Users select a role and enter a role-specific password; the system grants access to features based on the authenticated role.
* Renata is managing studio revenue and deposit tracking. This requirement is appropriate because a tattoo studio employs multiple independent artists who should not have access to total earnings or other artists' financial data.

**2. Integrity:**
* System must maintain data integrity by ensuring that every deposit entry is structurally bound to a unique Client ID and Appointment ID
* Renata's morning problem stems from a "shared notes app" where formatting is inconsistent, and data is easily lost. This requirement is appropriate because the system must guarantee that a deposit cannot exist floating in isolation without being attached to a specific person and a specific appointment date.

**3. Usability:**
* System's user interface must allow a user to complete a client deposit search or load the financial reporting view within 3 clicks from the main dashboard.
* Renata's workday is ever-changing and fast-paced. She is handling phone calls, checking in walk-ins, and managing artists simultaneously. A deep, confusing menu layout would slow her down; therefore, keeping core tasks accessible within a few actions ensures she can update records efficiently without interrupting her workflow.

***

### **Constraints:**
* The UI will be console-based
* Must use dotnet version 10

***

### **Prototype**
[See Image](https://github.com/anaech23/CS690-FinalProject-Renata/wiki/Prototype-Diagram)

***

### **Prioritization:**

**High:** Critical for baseline operations for the business (e.g., tracking revenue, artist availability & deposits for appointments)
1. Deposit Management (Record & Verify Payments)
* [FR-1.1 Verifying Deposit Before Appointment Confirmation](https://github.com/anaech23/CS690-FinalProject-Renata/issues/1)
* [FR-1.2 Record Deposit Amounts](https://github.com/anaech23/CS690-FinalProject-Renata/issues/2)
3. Scheduling & Availability Control
* [FR-3.1 Store Artist Leave Dates](https://github.com/anaech23/CS690-FinalProject-Renata/issues/5)
* [FR-3.2 Block Overlapping Appointments on Artist Schedules](https://github.com/anaech23/CS690-FinalProject-Renata/issues/6)
5. Manage Client Appointments (Create / View / Confirm)
* [FR-5.1 Create an Appointment](https://github.com/anaech23/CS690-FinalProject-Renata/issues/9)
* [FR-5.2 Appointment Validation & Confirmation](https://github.com/anaech23/CS690-FinalProject-Renata/issues/10)

**Medium:** Rely on critical features but add value & ease to existing client needs

2. Client History & Follow-up Session Tracking
* [FR-2.1 Select & Link Existing Appointment for Follow-Ups](https://github.com/anaech23/CS690-FinalProject-Renata/issues/3)
* [FR-2.2 Display Past Session Information](https://github.com/anaech23/CS690-FinalProject-Renata/issues/4)
4. Studio Reporting & Revenue Calculation
* [FR-4.1 Calculating Revenue & Total Deposits Received](https://github.com/anaech23/CS690-FinalProject-Renata/issues/7)
* [FR-4.2 Generate Revenue Reports by Date Range](https://github.com/anaech23/CS690-FinalProject-Renata/issues/8)

***

### **Domain Model:**
[See Image](https://github.com/anaech23/CS690-FinalProject-Renata/wiki/Domain-Model)
***

### **Activity Diagrams:**
[UC_1: Deposit Management (Record & Verify Payments)](https://github.com/anaech23/CS690-FinalProject-Renata/wiki/UC%E2%80%901:-Deposit-Management-(Record-&-Verify-Payments))
***
[UC-2: Client History & Follow-up Session Tracking](https://github.com/anaech23/CS690-FinalProject-Renata/wiki/FR%E2%80%901.2-Record-Deposit-Amounts)
***
[UC-3: Scheduling & Availability Control](https://github.com/anaech23/CS690-FinalProject-Renata/wiki/UC%E2%80%903:-Artist-Scheduling-&-Availability-Control)
***
[UC-4: Studio Reporting & Revenue Calculation](url)
***
[UC-5: Manage Client Appointments (Create / View / Confirm)](url)
***

### **UI Design:**
[See Page](https://github.com/anaech23/CS690-FinalProject-Renata/wiki/User-Interface-Design)
***

### **Architecture:**
[See Page](https://github.com/anaech23/CS690-FinalProject-Renata/wiki/Architecture-Design)