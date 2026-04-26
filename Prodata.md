# Prodata

Official App Documentation & User Guide
Complete manual for Jira Administrators, Project Managers, and PMOs.

## 1. Introduction
Welcome to Prodata! Prodata is the premier Atlassian Jira app designed to capture, manage,
and report on high-value project-level metadata without causing global custom field bloat.
This documentation will guide you through the three core pillars of the Prodata app:
**Global Configuration:** How Jira Admins define standard project fields.
**Project Metadata Panel:** How Project Managers update their project context.
**Portfolio Reporting:** How PMOs view cross-project data and export to CSV.

## 2. Global Field Configuration (Admin Guide)
The Global Configuration page is accessible only to Jira Administrators. This is where you
establish a single source of truth by defining the fields that will appear on every project's
metadata panel.
### 2.1 Adding a New Field
To capture new project data, administrators can create standardized fields.
Navigate to **Jira Settings > Marketplace Apps > Prodata Configuration**.

Use the field creation form to define your field properties:

**Label:** The name of the field (e.g., "Project Sponsor", "Budget").

**Field Type:** Select from 8 rich types including Text, Number, Date, User Picker, Color Picker, Dropdown, Multi-Dropdown, and Textarea.

**Options:** For dropdowns, provide comma-separated choices.

**Permissions:** Specify which Jira User Groups are allowed to edit this field, or leave blank to allow all project members.

Click Save to instantly deploy the field to all projects.

<img width="579" height="394" alt="create_field" src="https://github.com/user-attachments/assets/f3543882-c261-4209-b40d-a22ef9d3efcf" />

<img width="538" height="367" alt="permissions" src="https://github.com/user-attachments/assets/1aab99f0-cd98-495a-9fe9-9e145dc01ae6" />


### 2.2 Viewing Configured Fields
Below the creation form, administrators can manage the portfolio's active fields.
View a clear, tabular list of all currently configured fields.
Verify the field types, configuration options, and assigned permission groups.
Delete obsolete fields (Note: Deleting a field will permanently remove the associated data
from all projects)
<img width="660" height="391" alt="configured_fields" src="https://github.com/user-attachments/assets/5cd2b418-f671-436c-a4bc-fe220235305b" />


## 3. Project Metadata Panel (User Guide)
The Project Panel is where the actual project data is maintained. It lives directly within the project
context, making it incredibly accessible for Project Managers.

### 3.1 Updating Project Fields
Authorized project members can manage their specific metadata without needing global admin
rights.

Navigate to any Jira Project.

In the left-hand project sidebar, click on the Prodata link.
The panel will dynamically render all the fields configured by the Global Admin.
Users can interact with native-feeling components (like selecting a user from the User Picker or choosing a status from the Color Picker).
Click Save Changes to securely store the data.
Note on Permissions: If a field is restricted to specific Jira Groups, unauthorized users will see the
field as read-only.
<img width="515" height="358" alt="Project_Panel" src="https://github.com/user-attachments/assets/c52fab5f-7d81-4cb1-a2e9-ce9179b9a785" />
 

## 4. Portfolio Reporting & Export (PMO Guide)
The Reporting Hub is the ultimate tool for PMOs and leadership. It aggregates the data from
every individual project panel into a single, comprehensive view.

### 4.1 Viewing the Global Report
Get an instant bird's-eye view of your entire Jira portfolio.
Access the Prodata Reporting Hub from the main Jira top navigation menu.
The dashboard displays a master table. Each row represents a Jira Project, and each column
represents a globally configured Prodata field.
Easily spot missing data, critical project health statuses, or budget overruns without clicking
into individual projects.

### 4.2 Exporting Data to CSV
Take your data further by exporting it for external analysis.
Click the Export to CSV button located at the top of the Reporting Hub.
A complete dataset is generated and downloaded immediately.
Import the CSV into Microsoft Excel, Google Sheets, or advanced BI tools like Power BI or
Tableau to build executive dashboards and charts.
<img width="792" height="436" alt="report" src="https://github.com/user-attachments/assets/45d39164-3ab0-436a-9ef4-a45c604facfe" />
