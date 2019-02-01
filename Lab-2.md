# Lab 2 Assignment

## Team: 3-2

## Team Members:
**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

## Assignment Objective: 
The purpose of this assignment is to develop a single page application, using bootstrap and angular, which will display current weather and next five hours of weather forecast of city entered by the user.

## Languages Used:
HTML, CSS, Typescript

## Tool Used: 
WebStorm, GitHub

## Framework Used:
Bootstrap, Angular

## Introduction:
The Weather Report application is a single page application to display the weather details. The application has two input fields: State Code and City Name. Once user enter the correct state code and city name and click on Get weather Details current weather details and next five hours of data will be displayed.

## Design/Implementation:
### Develop Angular Project:
In order to create a Angular project we have followed below steps:
1. Installed Angular using command: **npm install -g @angular/cli**
2. Created new angular project using command: **ng new weatherReport**. This will create all the files and install packages required for any angular project.
3. Navigate to project directory: **cd weatherReport**
4. Installed tsLint using command: **npm install tslint typescript**
5. Installed Bootstrap using command: **npm install bootstrap**
6. In order to run the default angular project run the command: ng-serve. It will build the app and will start the web server on port 4200. To open the application on browser we used URL: http://localhost:4200/
7. Added weather component in project using command: **ng generate component weather**

**Wireframe:**
Before creating a UI of application we have created a draft wireframe.
![WireFrame](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/WireFrame.png)

**UI Design:**
Responsive UI for this application is created using HTML, CSS and Bootstrap classes in file 'weather.component.html'. We have created Bootstrap grid structure for different components of UI. Application has two input fields for user to enter the State Code and City Name on the left grid along with a button 'Get Weather Details'. On the right grid a default message is displayed instructing user to enter the required details and click on button. Once user enters the correct State Code, City Name and click on 'Get Weather Details' right grid will display the current weather of entered city and a new grid will be displayed at the bottom which has 5 columns which will display the next five hours of weather forecast. Below is the screenshot:


**Typescript Code:**

**Input:**
![Input](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/Input.png)

**Output:**
![Output](https://github.com/NehaNavgale/CS5551_AdvanceSoftwareEngineering/blob/master/Documentation/Lab-2/Output.png)

**Validation:**

**Issues:**

**Conclusion:**

 

