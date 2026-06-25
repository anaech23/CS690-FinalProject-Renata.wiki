### How the System is Built
The Harlow Street Tattoo application consists of 4 layers:
* Each layer has one specific job and only talks to the layer directly below it 
* This keeps the code organized, secure, and easy to update
> Note: if we decide to upgrade the system from a text-based console menu to a mobile app, we only need to replace the User Interface layer. The rest of our business logic and database code will remain the same

<img width="1132" height="654" alt="Screenshot 2026-06-25 001221" src="https://github.com/user-attachments/assets/13c6e4dc-3d98-43fb-b040-bd16f34197db" />
