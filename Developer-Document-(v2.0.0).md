## System Architecture
* **User Interface:** Provides the terminal-based interaction layer for studio staff
* **Business Logic:** Processes core operations, such as scheduling logic, deposit verification, and revenue calculations
* **Data Interface:** Acts as an abstraction layer, translating C# expressions into database commands
* **Database:** The persistence layer managing entities across Appointments, Payments, Artists, and Leaves tables

## Project Structure
* **`Data/`:** Contains the persistence logic and `StudioData.cs`
* **`DomainModel/`:** Holds core entities such as `Appointment`, `Artist`, `Client`, and `Payment`
* **`Services/`:** Implements the business logic layer, containing service-specific classes like `AppointmentService.cs`, `PaymentService.cs`, and `ReportService.cs`
* **`HarlowStTattooStudio.Tests/`:** A dedicated project for unit testing to ensure modular validation of services

## Testing & Quality Assurance
Core logic is verified through:
* **`AppointmentServiceTests.cs`:** Validates scheduling constraints and conflict blocking
* **`PaymentServiceTests.cs`:** Ensures data integrity for deposit entries and link validation
* **`ReportServiceTests.cs`:** Confirms the accuracy of revenue calculations
* **To Run Tests:** Execute `dotnet test` from the root project directory to verify system functionality

## Key Implementation Features (v2.0.0)
* **Data Integrity:** Every deposit is structurally bound to a unique Client ID and AppointmentID via the PaymentService to prevent orphaned financial records
* **Modularity:** Logic is decoupled from the UI, allowing ReportService and AppointmentService to be updated or tested without modifying terminal interaction code