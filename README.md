# A-Library-Management-System
Excited to share that I have officially wrapped up my Library Management System project! This journey involved deep dives into database logic, SQL joins, and mastering terminal operations. A huge step forward in my journey as a developer. 🚀"
📚 Library Management System (LMS)
A robust relational database solution designed to streamline library operations, including book inventory, member tracking, borrowing cycles, and fine management.

Shutterstock
Explore

📋 Table of Contents
About the Project

Key Features

Database Schema

Tech Stack

How to Run

Example Queries

ℹ️ About the Project
This project is a comprehensive Library Management System built using SQL. It tracks the entire lifecycle of a book, from acquisition to issuing, and handles financial penalties for late returns. It provides detailed reporting on library performance, member activity, and inventory distribution.

🚀 Key Features
Inventory Tracking: Manage books categorized by genre.

Circulation Management: Track which member has issued which book and its current status (Issued/Returned).

Fine Calculation: Automated penalty tracking for overdue books.

Analytical Reporting: Generate insights like most active borrowers, total fines collected, and category-wise book distribution.

🗄️ Database Schema
The database is built on four core relational tables:

Members: Stores contact details and membership start dates.

Categories: Defines the genre classification for books.

Books: Contains book metadata and links to their respective categories.

Book_Issues: Records the borrowing history, return dates, and current status.

Fines: Manages payment status and amounts for overdue issues.

🛠️ Tech Stack
Language: SQL (Structured Query Language)

Database Management: MySQL

Tools: MySQL Workbench / Command Line Interface

💻 How to Run
Clone the repository or copy the provided SQL script.

Open MySQL Workbench or your preferred SQL terminal.

Run the script: Copy and paste the provided code into your query editor and execute it.

Explore: Use the SELECT queries provided in the script to generate reports.

🔍 Example Queries
To get started with analyzing the data, try these queries:

Get total books borrowed by each member:

SQL
SELECT m.name, COUNT(bi.issue_id) AS Total_Books_Borrowed
FROM members AS m
JOIN book_issues AS bi ON m.member_id = bi.member_id
GROUP BY m.name;
Find members with unpaid fines:

SQL
SELECT m.name, f.fine_amount
FROM members AS m
JOIN book_issues AS bi ON m.member_id = bi.member_id
JOIN fines AS f ON bi.issue_id = f.issue_id
WHERE f.paid_status = 'Unpaid';
Developed with ☕ and SQL.
