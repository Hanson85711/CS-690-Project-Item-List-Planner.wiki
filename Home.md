This app was built based on the scenario given below for the CS690 Final Project.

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
  * NFR: [Usability: A new user should be able to understand how to create a trip within a minute on average and no more than 3 minutes.](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/11)
  * NFR: [Reliability: The system must be able to successfully create trip data with 5 failure runs at most out of 1000.](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/12)   
* UC2: Packing List Management
  * FR1: [User can add items to a list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/3)
  * FR2: [User can edit the name of items and quantity in a list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/3)
  * FR3: [User can delete items off a list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/3)
  * FR4: [User will mark items as packed/unpacked](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/3)
  * FR5: [Packing and Inventory List should have items sorted into categories](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/5)
  * FR6: [User should be able to create categories](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/5) 
  * NFR: [Usability: Users should take no more than 1 minute on average to edit individual items in list.](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/4)
  * NFR: [Usability: Users should be able to navigate to their item quickly in 30 seconds or less.](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/13)
* UC3: Inventory management
  * FR1: [System will show user a list of what items need to be restocked (Item count has hit 0)](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/6)
  * FR2: [User can add items to the inventory list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/9)
  * FR3: [User can edit item quantity in inventory list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/9)
  * FR4: [User can remove items off inventory list](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/9)
  * FR5: [Packing and Inventory List should have items sorted into categories](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/5)
  * FR6: [User should be able to create categories](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/5) 
  * NFR: [Usability: Users should be able to navigate to their item quickly in 30 seconds or less.](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/13)
* UC4: Shopping List Creation
  * FR1: [System will create a shopping list based on items left unpacked](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/8)
  * FR2: [System will omit items from list that still have stock in inventory](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/8)
  * NFR: [Reliability: System will fail at most 5 times out of 1000 experimental runs when automatically creating shopping list.](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/12) 
  * NFR: [Usability: Users should be able to navigate to their item quickly in 30 seconds or less.](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/13)
* UC5: Memory Management
  * FR1: [System will save the trips and respective packing lists to memory](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/7)
  * FR2: [User will be able to view and bring up the saved trips and respective packing lists](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/7) 

### Constraints
* The UI will be console-based.
* Required to use latest version of dotnet (10 currently)

## Prioritization

Highest Priority: [Trip Creation](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/1), [Edit Packing List](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/3), [Item Categorization](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/5), [Saving Trips To Memory](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/7). The highest priority I'm assigning is for the base functions of the software to work. This would mean user needs to be able to create a trip with an assigned packing list for said trip, save it, and be able to bring it up whenever they need it. Alongside this, I've assigned item categorization for organization in order to help user view the list in an organized and easier to read fashion. Otherwise without categories, the list would be an unorganized digital version of the messy list described in the scenario.

Medium Priority: [Shopping List Generation](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/8), [Inventory Management](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/9). The medium priority I'm assigning here is to work on the home inventory management. I believe for this to be pretty important but not as important as the core functions which is why this is medium priority. An inventory list will help reduce the chances of the user buying and stocking too many items that they already have at home. As this goes together with the goal of reducing duplicate item purchases and aiding organization, I've also assigned the automatic shopping list creation feature to go together with this. 

Lowest Priority: [Preset Packing Lists](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/2), [Restock List](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/issues/6). For the lowest priority, I've assigned the functions I deemed to be quality of life/helpful features but not absolutely necessary. For this, I've assigned the ability for the user to have preset packing templates/lists that will be assigned based on the trip type should they choose it. This will help reduce the headache of having to plan all the items and missing items off the list. In addition, I've also added the feature to generate a list of items that needs to be restocked for the home inventory. I don't deem this to be necessary as it is a low level feature that will help the user in maintaining a stocked home inventory but not crucial for the goal of trip planning specifically. Hence this is the lowest priority and I'm unsure if I'd include it in the end. 

## [Prototype](https://github.com/Hanson85711/CS-690-Project-Item-List-Planner/wiki/Prototype-Diagram)

