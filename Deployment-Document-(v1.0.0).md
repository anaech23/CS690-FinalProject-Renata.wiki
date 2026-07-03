# Software Deployment

Follow these setup and execution steps to download, compile, and execute the management application suite locally on your workstation.

## System Prerequisites
Before initializing compilation paths, confirm your workstation is configured with appropriate developer runtime contexts:
* **Required SDK Environment:** Microsoft .NET 10.0 SDK framework package or later.
* **Verification Command:** Check your installation status by executing `dotnet --version` inside a terminal emulator shell.

## Step-by-Step Environment Build Routine

```bash
# 1. Download project repository structure locally
git clone https://github.com/YOUR_GITHUB_USERNAME/HarlowStTattooStudio.git

# 2. Shift active shell directory into the root path configuration
cd CS690-FinalProject-Renata

# 3. Pull missing project dependencies and run compilation checks
dotnet build

# 4. Initialize binary assembly and target application runtime
dotnet run