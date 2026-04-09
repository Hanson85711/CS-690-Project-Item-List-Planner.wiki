# Version 1.0 Alpha

## Requirements
* If running using source files, .NET SDK (recommended) or .NET Runtime 

Operating System:
Windows, macOS, or Linux

**Verify Installation**

Run the following command to confirm .NET is installed:

```
dotnet --version
```

## Running the Application

### **Running the pre-compiled app.**

Download the corresponding release for your OS. Look for ItemPlanner-YourOSHere.Zip. 

Extract and run. 

**For Windows:**

Run 
```
ItemPlanner.exe
```

**For Mac/Linux:**

Run
```
ItemPlanner
```
### **Building and running via source files**

**Clone the repository or download the latest source code release ZIP file under releases and unzip**

```
git clone https://github.com/Hanson85711/CS-690-Project-Item-List-Planner.git
cd CS-690-Project-Item-List-Planner/ItemPlannerProject/ItemPlanner
```

**Restore Dependencies**

```
dotnet restore
```

**Build the Application**
```
dotnet build
```

**Running the Application**
```
dotnet run
```

## Troubleshooting
### "dotnet command not found"
1. Install .NET SDK from official site.
2. Restart Terminal and verify with ``` dotnet --version ```

### "Couldn't find a project to run."
Ensure you're currently in directory ItemPlanner.
Check current directory with:
```c#
cd // Windows
pwd // Mac/Linux
```

### "Permission Denied" (Mac/Linux)
Run ```chmod +x ItemPlanner```