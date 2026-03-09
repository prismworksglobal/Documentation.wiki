# 📚 User Guide: Collaborators for Jira
Welcome to the official documentation for Collaborators: Timesheets & Worklog Reports. This guide will show you how to effortlessly track time, view aggregated worklogs, and export timesheets directly from your Jira instance.

## 🚀 Overview
Collaborators provides crystal-clear visibility into where time is being spent across your projects. It operates in two main areas within Jira:

The Issue Panel: For micro-level tracking on individual tickets.

The Global Timesheet Report: For macro-level, cross-project reporting and CSV exports.

## 1️⃣ The Issue Context Panel
When you want to know exactly who has been working on a specific ticket (and for how long), the Issue Panel gives you an instant summary.

## How to use it:
Open any Jira Issue (Story, Task, Bug, Epic, etc.).

Look at the right-hand sidebar and locate the Collaborators panel.

The panel will automatically display a list of all users who have logged time on this specific issue, sorted by total time spent.
<img width="926" height="307" alt="Collaborators_Panel" src="https://github.com/user-attachments/assets/b15ac055-c69d-40c5-be08-eb7ce46e470b" />



## Filtering by Date
Want to know who worked on this ticket this week? Use the From and To date pickers at the top of the panel. The table will instantly recalculate the total time spent by each user strictly within that date range.

## Including Subtasks
Often, teams log their time on subtasks rather than the parent issue. Check the Include subtasks box. The app will automatically fetch all subtasks attached to the current issue, sum up the worklogs from every child ticket, and add them to the parent's total.
<img width="929" height="307" alt="Collaborators_Subtasks" src="https://github.com/user-attachments/assets/9a0d03d4-2fd0-4dd1-ac7b-beb33e7c3976" />

 

## 2️⃣ The Global Timesheet Report
The Global Report is a powerful dashboard for Scrum Masters, Project Managers, and Team Leads to generate aggregated timesheets across the entire Jira instance.

How to access the report:
Look at the main top navigation bar in Jira.

Click on the Apps dropdown menu.

Select Collaboration Report.

## Generating a Report
The report allows you to filter tens of thousands of worklogs in seconds.

Users: Select one or more specific team members. Leave this blank to search for everyone.

Projects: Select one or more specific projects. Leave this blank to search across all projects you have access to.

Dates: Select your From Date and To Date. (Note: If you do not select a start date, the system defaults to the last 60 days to ensure fast load times).

Click Generate Report.

 
<img width="869" height="410" alt="Collaborators_Report" src="https://github.com/user-attachments/assets/ad8c4bd7-5711-49ff-b486-2f5ba64a07ce" />

## Exporting to CSV
Once your report is generated, click the Export to CSV button. Your browser will instantly download a clean, human-readable .csv file.

Clean Data: Atlassian Account IDs are automatically converted to real Display Names (e.g., "John Doe").

Spreadsheet Ready: Issue summaries are safely formatted so commas and special characters won't break your columns in Excel or Google Sheets

## ⚠️ Troubleshooting & Limits
"The data set is too large to process..."
Collaborators is built securely on Atlassian Forge, meaning it operates within strict serverless execution limits. If you attempt to run a massive report (e.g., 5 years of history across an entire enterprise instance without any filters), the system will safely halt the request to prevent a server crash.

How to fix it: If you receive this timeout message, simply narrow your search criteria. Select a shorter date range (e.g., 1 to 3 months at a time) or filter the report down to specific Projects or Users.

Missing Users in the Dropdown
The User Picker queries your global Jira directory. Ensure the user has an active Jira license and has logged at least one worklog on an issue you have permission to view.

## 🔒 Security & Privacy Statement
Collaborators is built entirely on Atlassian's next-generation Forge platform.

Zero External Servers: We do not host, route, or process your data on any third-party databases.

100% Data Residency: Your worklogs and user data never leave your Jira instance. It is governed strictly by your organization's own Atlassian Cloud security configurations.

