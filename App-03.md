# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
![UML Case Diagram](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/app3umlcasediagram.png)
### UML: Class Diagram (16 Marks)
![UML Class Diagram](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/App3%20UML%20Class%20Diagram.png)
## Testing
### Example Screen Shots (36 Marks)
![Testing Images](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/App03Testing1.png)
![Testing Images](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/App3%20Testing.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/app3unittestingmaxminmean.png)
### Results of Unit Testing (44 Marks)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/app3testing1.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/app3testing2.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/app3testing3.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/app3testing4.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/app3testing5.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/app3testing6.png)
![Unit Testing](https://github.com/clements1992/CO453ConsoleApps/blob/master/ConsoleAppProject/TestingImages/app3testing7.png)

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. The application shows the highest and lowest mark, but doesn't show which student achieved these. It would be beneficial to add this function.
2. I haven't added a web front end yet. The application will be much more user friendly with a GUI.
3. If a mistake is made inputting a students grades there's no way of deleting this. This could be amended to add a function to delete the previous singular grade and retype it.
4. The application makes you input all student marks. This should be amended to add a search function for individual students.
5. The application makes you output all student marks. This should be amended to add a search function for individual students.