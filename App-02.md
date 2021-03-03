# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
![Class Diagram](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/App2%20UML%20Class%20Diagram.png)
## Testing
### Console Screen Shots (12 Marks)
![Console Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/BmiConsoleTesting.png)
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
### Web Screen Shots (12 Marks)
*Please replace these examples*    

<img src="https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/bmi1.png" width="400" />    
<img src="https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/bmi2.png" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Metric - Underweight | 45kg 157cm | 18 | 18 | ok |
| 02 | Metric - Underweight | 68kg 193cm | 18 | 18 | ok |
| 03 | Metric - Healthy | 45kg 152cm | 19 | 19 | ok |
| 04 | Metric - Healthy | 90kg 193cm | 24 | 24 | ok |
| 05 | Metric - Overweight | 59kg 152cm | 25 | 25 | ok |
| 06 | Metric - Overweight | 97kg 193cm | 26 | 26 | ok |
| 07 | Metric - Obese | 70kg 152cm | 30 | 30 | ok |
| 08 | Metric - Obese | 97kg 180cm | 30 | 30 | ok |
| 09 | Metric - Extremely Obese | 93kg 152cm | 40 | 40 | ok |
| 10 | Metric - Extremely Obese | 97kg 154cm | 40 | 40 | ok |
| 01 | Imperial - Underweight | 45kg 157cm | 18 | 18 | ok |
| 02 | Imperial - Underweight | 68kg 193cm | 18 | 18 | ok |
| 03 | Imperial - Healthy | 45kg 152cm | 19 | 19 | ok |
| 04 | Imperial - Healthy | 90kg 193cm | 24 | 24 | ok |
| 05 | Imperial - Overweight | 59kg 152cm | 25 | 25 | ok |
| 06 | Imperial - Overweight | 97kg 193cm | 26 | 26 | ok |
| 07 | Imperial - Obese | 70kg 152cm | 30 | 30 | ok |
| 08 | Imperial - Obese | 97kg 180cm | 30 | 30 | ok |
| 09 | Imperial - Extremely Obese | 93kg 152cm | 40 | 40 | ok |
| 10 | Imperial - Extremely Obese | 97kg 154cm | 40 | 40 | ok |

*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. When the BMi converter tells the user the catagory they fit into, there are no spaces between the text - beingunderweight for example. To make this look more proffesional this will need to be resolved.
2. There is too much dead space between the BAME message and the user results.
3. The methods for requesting height and weight are two separate methods, this could be refactored to be into one method.
4. The app needs a quit function
5. To improve the app further a range of colors/graphics should be used. Images could be used for the webb app.