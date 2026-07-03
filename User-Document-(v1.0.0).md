# User Manual for Harlow Street Tattoo Studio Management System

Welcome to the studio management portal. This document details how shop coordinators and managers use the terminal-based system to run daily operations.

## Main Navigation Loop
The software runs entirely via text prompts inside your terminal window. To select an option, type its corresponding bracketed number and press **[Enter]**. 

### Client Lifecycle Management
Keeping client records up to date is crucial for tracking consent forms and follow-ups.
1. Navigate to the **Clients Menu** by entering `1`.
2. Select `[1] View Clients` to print an active directory of all clients registered in the system, along with their contact information.
3. Select `[2] Add Client` to register a new patron. The system will prompt you for a first name, last name, and phone number. Upon completion, a unique, permanent tracking ID is generated automatically.

### Conflict-Aware Scheduling
Booking an appointment requires validating artist availability.
1. Navigate to the **Appointments Menu** by entering `2`.
2. Select `[2] Add Appointment`.
3. Select an active Client ID and Artist ID from the provided lists.
4. Input dates and times precisely matching the `MM-dd-yyyy HH:mm` structural formatting rules (e.g., `10-25-2026 13:00` for 1:00 PM).

> **Automated Conflict Guardrails:** The appointment processing engine automatically cross-references your input against active artist files. If the target artist has a scheduled conflict or is away on blocked leave, the interface will reject the slot allocation and display an error message.

### Booking Revocation (Cancellations)
If a client needs to cancel their tattoo session:
1. Choose `[3] Cancel Appointment` under the appointments sub-menu.
2. Provide the numeric Appointment ID tracking code.
3. The system will switch the appointment status to `Cancelled`, immediately freeing up that time block on the artist's books for walk-ins or other appointments.