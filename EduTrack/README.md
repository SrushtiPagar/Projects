Study Tracker – Core Java Application
📌 Project Overview
Study Tracker is a console-based Java application for recording and reviewing daily study activities. Users can add study logs, view saved records, export them to a CSV file, and generate summaries by date or subject.

The project demonstrates practical Core Java concepts, including object-oriented programming, Java Collections, the Date/Time API, file handling, exception handling, and menu-driven programming.
🚀 Features
- Add new study logs with a date, subject, duration, and description.
- View all recorded study logs.
- Export study records to a CSV file.
- Generate study summaries by date.
- Generate study summaries by subject.
- Calculate total study duration.
- Interact with the application through a menu-driven console interface.
- Handle file-operation errors using exception handling.
🛠️ Technologies and Concepts
- Language: Java (Core Java)
- Object-oriented programming: Classes, objects, encapsulation, constructors, and method overriding
- Collections: ArrayList, TreeMap
- Date and time: Java Date/Time API (LocalDate)
- File handling: FileWriter, try-with-resources
- Data export: CSV file handling
- Input and control flow: Scanner, enhanced for loop, switch statement, and do-while loop
- Error handling: Exception handling
📂 Project Structure
Study-Tracker/
├── StudyTracker.java
├── README.md
└── Screenshots/
    ├── 01_Insert_Study_Log.png
    ├── 02_View_Study_Logs.png
    ├── 03_CSV_Export.png
    ├── 04_Summary_By_Date.png
    └── 05_Summary_By_Subject.png
🧩 Main Classes
StudyLog
Represents one study record and stores:
- Date
- Subject
- Duration
- Description
StudyTracker
Manages study records and provides operations such as:
- InsertLog() – adds a study record.
- DisplayLog() – displays saved study records.
- ExportToCSV() – exports records to a CSV file.
- SummaryByDate() – summarizes study activity by date.
- SummaryBySubject() – summarizes study activity by subject.
Study_Tracker
Provides the menu-driven console interface through which users access the application's features.
▶️ How to Compile and Run
1. Open a terminal in the project directory.
2. Compile the Java source file:
   javac StudyTracker.java
3. Run the class that contains the application's main() method. Based on the class name in the project description, the command is:
   java Study_Tracker
Note: The project details supplied list the source file as StudyTracker.java but identify the menu class as Study_Tracker. In Java, the filename must match the name of a public top-level class. Check your actual source file and main() class, then adjust the compile/run commands if their names differ. For example, if the public main class is Study_Tracker, its source file should be named Study_Tracker.java.

📸 Screenshots
The screenshots below illustrate the application's main workflows. The image links currently point to the URLs supplied with the project description; update them if the screenshots are stored in a different repository.
1. Insert Study Log

2. View Study Logs

3. CSV Export

4. Summary by Date

5. Summary by Subject

📚 Java Concepts Demonstrated
- Classes and objects
- Encapsulation
- Constructors
- Method overriding
- ArrayList and TreeMap
- Enhanced for loop
- switch statement and do-while loop
- Scanner for console input
- LocalDate for date handling
- FileWriter and try-with-resources
- Exception handling
- CSV export
🎯 Learning Outcomes
This project provided practical experience in combining Core Java concepts to build a menu-driven console application. It strengthened understanding of collections, date management, file operations, exception handling, CSV export, and summarizing records by different criteria.
