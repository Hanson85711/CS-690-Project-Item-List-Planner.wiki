Welcome to the CS-690-Project-Item-List-Planner wiki!

##  Scenario Given

A Day in the Life of Clara

Clara wakes up excited—it’s the day before her weekend getaway. She grabs a notepad to start making her packing list but quickly gets distracted by a call from a friend who’s joining her on the trip.

“I’ll finish the list later,” Clara says, tossing the notepad onto the table.

Late Morning

At work, Clara mentions her trip to her colleague Jack, who asks, “Did you pack sunscreen? I always forget that.” Clara laughs nervously, realizing she hadn’t even thought about sunscreen. She adds it to her mental list, hoping she won’t forget it again.

Lunch

During lunch, Clara scrolls through a travel blog for packing tips. “Don’t forget chargers, toiletries, and snacks,” the post reads. Clara jots down a few more items on a sticky note but feels overwhelmed by the growing list.

“I wish there was an easier way to organize this,” she mutters.

Afternoon

On the way home, Clara stops by a store to pick up some last-minute items.As she walks through the aisles, she wonders if she already has enough toiletries at home.“I think I do,” she says but grabs extras just in case.

Evening

Back home, Clara starts packing her suitcase. Halfway through, she realizes she forgot to buy a power adapter for her international trip. “Great,” she sighs, adding it to a late-night shopping trip.

Looking at her messy checklist, Clara thinks, “I really need a better system to keep track of this.”

##  Business Requirement 
This software will aim to aid the user in reducing forgotten items and duplicate purchases by providing functions that aid in trip planning and organized packing tracker. 

### Use Cases
* UC1: Trip creation and planning
  * FR1: [User can create a trip with destination, date, and trip type (e.g. beach day trip, business, international, etc...)](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/1)
  * FR2: [System will have preset recommended packing lists based on trip type](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/2)
* UC2: Packing List Management
  * FR1: [User can add items to a list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/3)
  * FR2: [User can edit the name of items and quantity in a list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/3)
  * FR3: [User can delete items off a list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/3)
  * FR4: [User will mark items as packed/unpacked](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/3)
  * NFR: [Users should take no more than 1 minute on average to edit individual items in list.](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/4)
* UC3: Inventory management
  * FR1: [System will show user a list of what items need to be restocked (Item count has hit 0)](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/6)
  * FR2: [User can add items to the inventory list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/9)
  * FR3: [User can edit item quantity in inventory list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/9)
  * FR4: [User can remove items off inventory list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/9)
* UC4: Shopping List Creation
  * FR1: [System will create a shopping list based on items left unpacked](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/8)
  * FR2: [System will omit items from list that still have stock in inventory](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/8)
* UC5: Memory Management
  * FR1: [System will save the trips and respective packing lists to memory](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/7)
  * FR2: [User will be able to view and bring up the saved trips and respective packing lists](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/7) 
* UC6: Item Classification
  * FR1: [Packing and Inventory List should have items sorted into categories](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/5)
  * FR2: [User should be able to create categories](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/5) 

### Constraints
* The UI will be console-based.
* Required to use latest version of dotnet (10 currently)

