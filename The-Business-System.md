# Introduction
We have a completely custom Business system that can be kind of Complex. to get started you will need the $100,000 to buy your business license. Once you get your business license you need to set your Industry. Your Industry sets what your business is based on.

## Industries
We currently have 3 Industries Mining, Logging and Farming. Currently these only Effect what materials you can turn in for Business supplies.

## Business Supplies System
Your Business uses Supplies to maintain operations and to earn you money. If your business runs out of Supplies you essentially have to "Layoff Employees" so you get fined $250,000 for running out of supplies.

### How to add Business Supplies
To add Supplies to your business you need to hold an item that you can turn in for Supplies (Find the Table Below) and type _/ps dbs {Amount}_ this will deposit those items into your business as supplies.

### How to check Business Supplies
You can check both how much Business supplies you use per PayCycle (30Minutes) and how many Supplies you currently have in stock by doing _/ps cs_

### Supplies Worth Table
Items that can Be Turned in for supplies and their values are listed below.

**Mining Industry:**
* _Iron Ore_ - 1 Supplies
* _Iron Ingot_ - 2 Supplies
* _Gold Ore_ - 3 Supplies
* _Gold Ingot_ - 4 Supplies
* _Diamond_ - 10 Supplies
* _Emerald_ - 15 Supplies
* Redstone - 1 Supplies

**Logging Industry:**
* _Logs All Types_ - 1 Supplies

**Farming Industry:**
* _Wheat_ - 1 Supplies
* _Carrots_ - 1 Supplies
* _Golden Carrots_ - 4 Supplies
* More to Be added Soon.

## Employees:
you can hire employees buy doing _/ps sv hire_ hiring an employee costs $10,000 every employee makes your Business use 1.25 more Supplies per pay cycle. Employees have stats that can change over time so you have to monitor your employees to make sure they are still all profiting. to verify an Employee is profitable do _/ps sv employee list_ this lists your employees stats Revenue is the total the employee is bringing in and Salary is what you are paying that employee to make that Revenue. An employees profit is figured by_ Revenue - Salary = profit_ a positive number is profit a negative number is an employee that is costing your business money. To fire and employee just simply do _/ps sv fire {Employee ID}_

## Corporations
After you have grown your business enough(20 Employees) You will have to upgrade your Business License to a Corporation License this costs $1,000 000 and allows you to Hire an unlimited number of employee's.
Corporations are still under development and will have more add features soon.

## Warehouses
Warehouses allow your Business to store more supplies. Warehouses cost $1,000,000 and allow you to hire 10 additional Employees and allow you to store 500 more Supplies. The benefits of warehouses stack indefinitely. Buying a warehouse will spawn a warehouse right in front of you. to plan the spawning of your warehouse do _/warp warehouse_ to see the model. The polished granite in front marks how it spawns relative to you. To buy a warehouse do _/buywarehouse_

## Factories
Factories allow your Business to hire more employees. Factories cost $10,000,000 and allow you to hire 50 additional Employees. The benefits of Factories stack indefinitely. Buying a Factory will spawn a factory right in front of you. to plan the spawning of your factory do _/warp factory_ to see the model. The polished granite in front marks how it spawns relative to you. To buy a factory do _/buyfactory_

# Taxes
Once you start a business you start to branch off from just Property tax. Owning a business makes you apply to both Commercial Tax brackets and Commercial Taxes. First Off Businesses pay property tax on all land owned by the Business owner. The tax rate for a business is 2.5% of property value. Your property value is updated every pay cycle and you are taxed based off of the new value. On top of the Value tax you pay  

## Commercial Property tax 
For you warehouses and factories The tax for each warehouse and factory is 2% of the price you paid for them.

## Capital Gains Tax
Once you start turning bigger profits on your business you will begin paying Capital Gains Tax. The tax brackets are as Followed. Your tax bracket is based off of your business profits.
* $10,000 - $100,000 -- 1.4%
* $100,001 - $500,000 -- 2%
* $500,001 - $900,000 -- 3%
* $900,001+ -- 4%
