# Technical Architecture & System Domain Blueprint - Iteration 1

This technical specification details the software architectural decisions, runtime constraints, and behavioral logic implementing the Harlow Street Tattoo Studio application framework.

## Framework Topology
* **Target Runtime Engine:** .NET 10.0 Console Architecture.
* **Build Directives Enabled:** `ImplicitUsings` (streamlines code overhead by automatically injecting implicit global system namespaces) and `Nullable` (enforces compile-time checking against null values).
* **Data Persistence Strategy:** Lightweight in-memory lookup collections (`List<T>`). Fields utilize isolated application memory addresses to simulate records without external database engines.

## Domain Model Registry
The core business rules are strictly typed within the `HarlowStTattooStudio.DomainModel` namespace.

```csharp
// Key fields mapped directly inside our structural layer:
public class Appointment 
{
    public int AppointmentId { get; set; }
    public int ClientId { get; set; }
    public int ArtistId { get; set; }
    public DateTime AppointmentStart { get; set; }
    public DateTime AppointmentEnd { get; set; }
    public AppointmentStatus Status { get; set; } // Scheduled = 0, Cancelled = 1
}