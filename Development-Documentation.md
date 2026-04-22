## Overview Version 3.0

The Item List Planner is a console-based application built using .NET 10.0 to help users organize item packing lists for their trip planning.

The application allows users to:

* Create and manage trip data, packing lists, and home inventory. 
* Add, edit, and remove items
* Create a tailored shopping list based on missing items from packing list.
* Persist data through file storage via .txt files. 
* Interact through a lightweight console UI app. 

## Tech Stack
* **Language:** C#
* **Framework:** .NET 10.0
* **Libraries:** Spectre Console
* **Architecture:** Layered
* **Data Storage:** Local File system via text files
* **Testing:** XUnit 

## Pre-Requisites
**Ensure .NET 10.0 is installed prior to running the source code directly.**


## Running and Building
**Make sure your terminal is in the root project directory (ItemPlanner) before running these.** 

**Running the application**

Download the latest release version for your corresponding OS and run the included ItemPlanner file.

**Running the project using source files**
```
dotnet run
```
**Building the project**

```
dotnet publish -c Release
```
## File Overview

**Menu/UI**
* ConsoleUI.cs: Handles the main console UI along with trip creating UI
* ConsolePackingListUI.cs: Handles console UI functionality for PackingLists
* ConsoleInventoryListUI.cs: Handles console UI functionality for Inventory
* Program.cs: Initiates the Console UI app

**Class Data**
* Domain.cs: Stores the app's base data classes. 

**Data Handling**
* DataManager.cs: Reads Trip File Data and handles saving new incoming trip data. 
* PackingListManager.cs: Handles reading Packing List data and generating unique file names for new packing list files.
* InventoryManager.cs: Handles file data and manipulation for the Inventory List.  

**Saving to File**
* FileSaver.cs: Handles parsing and saving the trip and packing list data into a .txt file for system to read later. 

