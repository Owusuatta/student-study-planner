The Student Study Planner is a web-based application designed to help students organize their study tasks, track deadlines, and manage their academic workload efficiently. Built with PHP and MySQL, it provides a clean, intuitive interface for adding, completing, and deleting study tasks.

Features

Add Study Tasks: Create tasks with subjects, descriptions, and due dates
Task Management: Mark tasks as completed or delete them
Visual Organization: Color-coded tasks based on status (pending, completed, due soon, overdue)
Filtering System: Filter tasks by subject for better organization
Responsive Design: Works on both desktop and mobile devices
User-Friendly Interface: Clean, modern design with intuitive navigation
Technologies Used

Frontend: HTML5, CSS3, JavaScript
Backend: PHP
Database: MySQL
Icons: Font Awesome
Server: XAMPP (Apache)
Installation Guide

Prerequisites

XAMPP installed on your computer
Web browser (Chrome, Firefox, Safari, or Edge)
Step-by-Step Installation

Start XAMPP Services

Open the XAMPP Control Panel
Start Apache and MySQL services
If MySQL doesn't start on port 3306, change it to port 3307:
Open C:\xampp\mysql\bin\my.ini
Find the line: port = 3306
Change it to: port = 3307
Save the file and restart MySQL
Set Up Project Files

Navigate to C:\xampp\htdocs\
Create a new folder named study_planner
Copy all the PHP files into this folder:
index.php (main application)
db.php (database connection)
complete_task.php (mark tasks as complete)
delete_task.php (delete tasks)
setup.php (database setup)
Initialize the Database

Open your web browser
Go to http://localhost/study_planner/setup.php
This will create the necessary database and tables
Update phpMyAdmin Configuration (if using port 3307)

Open C:\xampp\phpMyAdmin\config.inc.php
Find the line: $cfg['Servers'][$i]['port'] = '3306';
Change it to: $cfg['Servers'][$i]['port'] = '3307';
Save the file
Access the Application

Open your web browser
Go to http://localhost/study_planner/
Start adding your study tasks!
File Structure

study_planner/
│
├── index.php              # Main application file
├── db.php                 # Database connection settings
├── complete_task.php      # Handles task completion
├── delete_task.php        # Handles task deletion
├── setup.php              # Database initialization script
└── README.md              # This file
Database Schema

The application uses two main tables:

Subjects Table

id (INT, Primary Key, Auto Increment)
name (VARCHAR(100))
created_at (TIMESTAMP)
Tasks Table

id (INT, Primary Key, Auto Increment)
subject_id (INT, Foreign Key)
task_description (TEXT)
due_date (DATE)
status (ENUM: 'pending', 'completed')
created_at (TIMESTAMP)
updated_at (TIMESTAMP)
How to Use

Adding a New Task

Fill in the subject (e.g., "Mathematics")
Enter a task description
Select a due date
Click "Add To Planner"
Completing a Task

Click the "Complete" button next to any pending task
The task will be marked as completed and appear with a green border
Deleting a Task

Click the "Delete" button next to any task
The task will be permanently removed from your planner
Filtering Tasks

Use the subject filter dropdown to view tasks for a specific subject only
Select "All Subjects" to view all tasks again
Troubleshooting

Common Issues

MySQL won't start in XAMPP

Check if port 3306 is being used by another application
Change MySQL to use port 3307 instead
"Database connection failed" error

Make sure MySQL is running in XAMPP
Verify the port number in db.php matches your MySQL port
phpMyAdmin connection error

Update the port setting in config.inc.php to match your MySQL port
Page not found error

Ensure all files are in the htdocs/study_planner folder
Make sure Apache is running in XAMPP
Getting Help

If you encounter any issues:

Check that all services are running in XAMPP
Verify the file locations are correct
Ensure the database was initialized using setup.php
Customization

You can customize the application by:

Modifying the CSS in index.php to change the appearance
Adding new fields to the database tables
Extending functionality with new features
Browser Compatibility

This application works on all modern browsers including:

Google Chrome
Mozilla Firefox
Microsoft Edge
Safari
Happy Studying!
