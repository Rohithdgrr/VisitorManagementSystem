    VISITOR MANAGEMENT SYSTEM
```Overview```
The Visitor Management System is a Java-based console application designed to manage visitor records for an organization. It allows users to register visitors, check them out, generate visitor passes, and view all visitor records. The system stores visitor data in a file and logs actions for auditing purposes.

Features
Register Visitor: Capture visitor details (name, contact, purpose) and record entry time.
Check-Out Visitor: Mark a visitor as checked out with an exit timestamp.
Generate Pass: Create a unique pass ID for a visitor.
View Visitors: Display all visitor records stored in the system.
File-Based Storage: Persist visitor data and logs in text files.
Action Logging: Maintain a log of all actions (e.g., registrations, check-outs, pass generations).

Prerequisites
Java Development Kit (JDK): Version 8 or higher.
Operating System: Any OS that supports Java (Windows, macOS, Linux).
Text Editor or IDE: Any Java-supported IDE like IntelliJ IDEA, Eclipse, or VS Code.

Installation
Clone the Repository:git clone https://github.com/your-username/visitor-management-system.git
Navigate to the Project Directory:cd visitor-management-system
Ensure JDK is Installed:Verify Java is installed by running:java -version
If not installed, download and install it from Oracle JDK or use an open-source alternative like OpenJDK.

Usage
Compile the Code:
javac -d . src/VisitorManagementSystem.java
This compiles the Java source code, assuming the file is in a src directory.

Run the Application:
java VisitorManagementSystem

The program will create a data directory to store visitors.txt (visitor records) and logs.txt (action logs).

Interact with the Menu:
Choose options 1–5 to perform actions:
1: Register a new visitor.
2: Check out a visitor by name.
3: Generate a visitor pass.
4: View all visitor records.
5: Exit the application.


Project Structure
visitor-management-system/
├── data/
│   ├── visitors.txt  # Stores visitor records
│   └── logs.txt     # Stores action logs
├── src/
│   └── VisitorManagementSystem.java  # Main Java source file
└── README.md        # Project documentation

File Storage
visitors.txt: Stores visitor data in CSV format (name, contact, purpose, timeIn, timeOut).
logs.txt: Logs actions with timestamps (e.g., visitor registration, check-out, pass generation).

Example Interaction
=== Visitor Management System ===
1. Register Visitor
2. Check-Out Visitor
3. Generate Pass
4. View All Visitors
5. Exit
Choose an option: 1
Enter name: John Doe
Enter contact: 123-456-7890
Enter purpose: Meeting
Visitor registered successfully.

Contributing
Fork the repository.
Create a new branch (git checkout -b feature-branch).
Make your changes and commit (git commit -m "Add feature").
Push to the branch (git push origin feature-branch).
Create a pull request.

