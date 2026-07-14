## System Architecture
* **User Interface (Presentation Layer):** Provides the terminal-based interaction layer for studio staff to manage clients, appointments, payments, artists, and leave requests
* **Business Logic:** Implements the application's core functionality, including appointment scheduling, artist availability checks, deposit verification, payment processing, and revenue calculations, while enforcing business rules
* **Data Layer:** Uses a `StudioData` class to hold application data in memory using C# collections (List<T>). The class includes methods to serialize the entire state of the application to a JSON file (`studio_data.json`) and deserialize it back into memory, ensuring data persistence across application sessions.

## Project Structure
* **`Data/`:** Contains the persistence logic and `StudioData.cs`
* **`DomainModel/`:** Holds core entities such as `Appointment`, `Artist`, `Client`, and `Payment`
* **`Services/`:** Implements the business logic layer, containing service-specific classes like `AppointmentService.cs`, `PaymentService.cs`, and `ReportService.cs`
* **`Menus/`:** Implements the user interface layer, containing classes like `AppointmentMenu`, `PaymentMenu`, and `ReportMenu`
* **`HarlowStTattooStudio.Tests/`:** A dedicated project for unit testing to ensure modular validation of services

## Testing & Quality Assurance
Core logic is verified through:
* **`AppointmentServiceTests.cs`:** Validates scheduling constraints and conflict blocking
* **`ClientServiceTests.cs`:** Validates clients are added successfully and ensures duplicate phone numbers are not entered
* **`LeaveServiceTests.cs`:** Validates leave dates and prevents overlapping leave
* **`PaymentServiceTests.cs`:** Ensures data integrity for deposit entries and link validation
* **`ReportServiceTests.cs`:** Confirms the accuracy of revenue calculations
* **To Run Tests:** Execute `dotnet test` from the root project directory to verify system functionality

## Key Implementation Features (v3.0.0)
* **Data Integrity:** Every deposit is structurally bound to a unique Client ID and AppointmentID via the PaymentService to prevent orphaned financial records. Sensitive revenue information is only accessible by entering an administrator password
* **Modularity:** Logic is decoupled from the UI, allowing services to be updated or tested without modifying terminal interaction code