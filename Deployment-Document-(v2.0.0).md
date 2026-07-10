# Software Deployment

Follow the setup and execution procedures below to deploy and run the management system.

## System Prerequisites
First, ensure your workstation meets the following requirement:
* **Required SDK Environment:** Microsoft .NET 10.0 SDK framework package or later.

## GitHub Release Download Option
Users may download the latest published release zip file from the GitHub Releases page (v2.0.0).

1. Download the latest `.zip` release package.
2. Extract the contents of the ZIP file.
3. Run the included console application executable.

## Step-by-Step Local Environment Build Routine

```bash
# 1. Clone the project repository
git clone https://github.com/anaech23/HarlowStTattooStudio.git

# 2. Navigate to the project folder
cd CS690-FinalProject-Renata

# 3. Build the application
dotnet build

# 4. Launch the application
dotnet run

