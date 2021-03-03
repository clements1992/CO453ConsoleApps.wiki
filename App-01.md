# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. <s>Output a heading with the name of the application and the name of the programmer.</s>
2. <s>Input any valid distance measured in miles</s>
3. <s>Convert that distance into feet</s>
4. <s>Output the equivalent distance in feet</s>
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. <s>Output a heading with the name of the application and the name of the programmer.</s>
2. <s>Input miles and convert it to feet.</s>
3. <s>Input feet and convert it to miles.</s>
4. <s>Input miles and convert it to metres.</s>
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. <s>Output a heading with the name of the application and the name of the programmer.</s>
2. <s>Prompt the user to select which unit to convert from (Miles, Feet or Metres).</s>
3. <s>Prompt the user to select which unit to convert to (Miles, feet or Metres).</s>
4. <s>Convert the from distance entered into the to distance using the selected units.</s>
5. <s>Output the distance in the to distance units.</s>
## Design: UML Activity Diagram

### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![Screen Shot](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/UML%20Class%20Diagram.png)

*This was completed in Visual Studio which cannot display the relationships and therefore gets less marks (2) than the same diagram completed in Visual Paradigm.*
## Testing: Screen Shots (16 Marks)

![Screen Shot](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/Feet%20to%20Metres.png)
![Screen Shot](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/Feet%20to%20Miles.png)
![Screen Shot](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/Metres%20to%20Feet.png)
![Screen Shot](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/Metres%20to%20Miles.png)
![Screen Shot](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/Miles%20to%20Feet.png)
![Screen Shot](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/Miles%20to%20Metres.png)
## Unit Testing (24 Marks)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/FeetToMetresUnitTesting.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/FeetToMilesUnitTesting.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/MetresToFeetUnitTesting.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/MetresToMilesUnitTesting.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/MilesToFeetUnitTesting.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/MilesToMetresUnitTesting.png)


*This screen shot needs replacing by the students own unit testing*
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 | ok |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1 | ok |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2 | ok |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.34 | ok |
| 06 | Miles to Metres | miles = 1.0 | 3218.69 | 3218.69 | ok |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1 | ok |
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 2 | ok |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | ok |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | ok |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1 | ok |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2 | ok |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | App crashes | Add code to correct |
| 02 | Invalid unit | choice = 55 | Error Message | App continues with no correct choice | Add code to correct |
| 03 | Invalid number | choice = "miles" | Error Message | App crashes | Add code to correct |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. The application should prevent from selecting two of the same from distance and to distance. Eg. Convert metres to metres.
2. The application should cut off at 3 decimal places to prevent from an answer like 0.00084846.
3. The application should prevent the user from inserting anything less than 1 unit. eg. 0 metres to feet.
4. The application should prevent the user from typing in anything other than miles, metres or feet. Currently they can type in anything and the application will not recognise this as an issue.
5. The application should prevent the user from typing in anything other than a number. Currently they can type in 'two' when the application requests a distance to convert from.
