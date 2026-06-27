# Calculator Java

A desktop calculator application built with Java Swing. The app opens a
calculator window where users can perform common calculator operations such as
addition, subtraction, multiplication, division, percentage, sign change, decimal
input, and clear.

## Software Used

- Java JDK
- Visual Studio Code
- VS Code Java extensions
- Terminal or Command Prompt

## Languages And Technologies Used

- Java
- Java Swing for the desktop user interface
- Java AWT for layout, colors, fonts, and events

## Project Structure


Calculator-java/
|-- README.md
|-- src/
|   |-- App.java
|   |-- Calculator.java
|   |-- App.class
|   `-- Calculator.class
`-- bin/
    |-- App.class
    |-- Calculator.class
    `-- Calculator$1.class

## Main Files

- `src/App.java` is the entry point of the application.
- `src/Calculator.java` contains the calculator window, buttons, layout, and
  calculation logic.
- `bin/` contains compiled Java `.class` files.

## Requirements

Install Java JDK before running the project.

Check Java:


java -version


Check Java compiler:


javac -version


If both commands show a version number, Java is ready.

## Start The Project

Open a terminal and go to the project folder:


cd /Users/abhiram/Documents/GitHub/Calculator-java


Compile the Java source files into the `bin` folder:


javac -d bin src/*.java


Run the calculator:


java -cp bin App

The calculator desktop window should open after running the command above.

## Open The Project

Open the project folder in Finder on macOS:


open .


Open the project in Visual Studio Code:


code .


If `code .` does not work, open VS Code manually and choose:


File -> Open Folder -> Calculator-java

## Run Existing Compiled Files

If the `bin` folder already has compiled `.class` files, you can run the app
without compiling again:

cd /Users/abhiram/Documents/GitHub/Calculator-java
java -cp bin App

## Rebuild From Scratch

Use this when you want to remove old compiled files and create fresh ones.

On macOS or Linux:

cd /Users/abhiram/Documents/GitHub/Calculator-java
rm -rf bin
mkdir bin
javac -d bin src/*.java
java -cp bin App

On Windows Command Prompt:

cd path\to\Calculator-java
rmdir /s /q bin
mkdir bin
javac -d bin src\*.java
java -cp bin App

## Migration

No migration is required for this project.

This is a Java desktop application. It does not use a database, backend server,
or migration tool. To update the project, edit the Java files, compile again,
and run the application.

## How It Works

1. `App.java` starts the program.
2. `App.java` creates a new `Calculator` object.
3. `Calculator.java` creates the desktop window using Swing.
4. Buttons are added to the calculator using a grid layout.
5. Button clicks are handled with Java event listeners.
6. The result is displayed at the top of the calculator window.

## Calculator Features

- Addition
- Subtraction
- Multiplication
- Division
- Percentage
- Positive and negative number toggle
- Decimal input
- Clear button
- Desktop GUI window

## Notes

- This project does not use Maven or Gradle.
- This project does not require `npm install`, `pip install`, or any database
  setup.
- After changing Java code, run `javac -d bin src/*.java` again before running
  the app.
