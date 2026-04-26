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

<img width="796" height="440" alt="create_field" src="https://github.com/user-attachments/assets/fa1a576e-0efa-4949-b1c3-4f4a2fac2ae7" />

<img width="781" height="476" alt="permissions" src="https://github.com/user-attachments/assets/66fd3ffc-26fb-4843-9f5d-3e4c7f6f2eff" />




### 2.2 Viewing Configured Fields
Below the creation form, administrators can manage the portfolio's active fields.
View a clear, tabular list of all currently configured fields.
Verify the field types, configuration options, and assigned permission groups.
Delete obsolete fields (Note: Deleting a field will permanently remove the associated data
from all projects)
<img width="760" height="391" alt="configured_fields" src="https://github.com/user-attachments/assets/28ef8ba3-269f-4727-aea4-461f2c803dc1" />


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
<img width="715" height="458" alt="Project_Panel" src="https://github.com/user-attachments/assets/6c300c06-b558-4c30-b044-fb90a4954c97" />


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
<img width="792" height="336" alt="report" src="https://github.com/user-attachments/assets/b2ce4389-2fe2-46af-b68d-0cbb7fa10ff8" />
