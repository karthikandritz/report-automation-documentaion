# SCADA Report Automation – User Guide

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Application Overview](#2-application-overview)
- [3. Getting Started](#3-getting-started)
- [4. Application Navigation](#4-application-navigation)
- [5. Report](#5-report)
- [6. DGR Report](#6-dgr-report)
- [7. Pre-configured Reports](#7-pre-configured-reports)
- [8. Zero-String Report](#8-zero-string-report)
- [9. Inverter Data Report](#9-inverter-data-report)
- [10. Tracker Angle Report](#10-tracker-angle-report)
- [11. Email Configuration](#11-email-configuration)
- [12. Troubleshooting and Common Issues](#12-troubleshooting-and-common-issues)
- [13. Frequently Asked Questions](#13-frequently-asked-questions)
- [14. Glossary](#14-glossary)
- [15. Support and Contact Information](#15-support-and-contact-information)

## 1. Introduction

Continuous monitoring of equipment in solar power plants is essential for identifying operational abnormalities, detecting equipment faults, and supporting timely maintenance or replacement. Effective monitoring helps maintain plant reliability and achieve expected power generation levels.

SCADA Report Automation is a web-based application designed to generate reports using equipment data stored in metrics servers. The application enables users to access real-time and historical equipment data through reports, supporting operational monitoring, performance analysis, and fault investigation.

### 1.1 Purpose of This Document

This user guide introduces the application and provides instructions for navigating its pages, understanding its features, configuring report parameters, and generating reports.

### 1.2 Intended Audience

- Clients using the SCADA Report Automation application.
- Employees of the ANDRITZ SCADA Report Automation team.
- SCADA engineers involved in solar plant monitoring and reporting.

### 1.3 Scope

This guide covers application navigation, report generation features, email configuration, and supported report output formats.

## 2. Application Overview

SCADA Report Automation provides a centralized interface for generating reports from solar power plant equipment data. Users can generate reports based on real-time measurements and historical data stored in metrics servers. These reports support the assessment of equipment operating conditions and plant performance.

### 2.1 Key Capabilities

- Generate reports using real-time equipment data.
- Generate reports using historical equipment data.
- Access specialized reporting pages for solar plant equipment.
- Access pre-configured reports.
- Configure email-related settings.
- Generate reports in supported Excel and PDF formats.

### 2.2 Supported Report Formats

| Format | Description |
| --- | --- |
| Excel | Spreadsheet format suitable for reviewing and analyzing report data. |
| PDF | Document format suitable for viewing and sharing formatted reports. |

The availability of each output format for individual report types will be documented in the corresponding feature section.

### 2.3 Summary

The application provides a common interface for accessing solar plant equipment reports and supports operational monitoring through real-time and historical data reporting.

## 3. Getting Started

This section describes the prerequisites and procedures required to access the SCADA Report Automation application.

### 3.1 Prerequisites

- Access to the ANDRITZ server environment.
- Connectivity to the respective remote client network.
- Access to the client server on which the application is hosted.
- A web browser and the application URL for the respective client environment.

### 3.2 Application Access

SCADA Report Automation is hosted locally on client-side servers and operates over HTTP within the respective client network.

1. Connect to the ANDRITZ server environment.
2. Establish a connection to the respective remote client network.
3. Access the client server on which the application is hosted.
4. Open a web browser.
5. Enter the application URL associated with the client server.
6. Wait for the application to load.

Upon successful access, the application displays its main interface with the **Report** page selected by default.

### 3.3 Authentication and User Permissions

The application does not require application-level authentication or login credentials.

All application features are available to users who have the necessary network and server access. The application does not implement role-based access restrictions.

### 3.4 Summary

Users must establish connectivity to the respective client environment before accessing the application. Once connected, users can access the application through a web browser and utilize all available reporting features without additional application-level authentication.

## 4. Application Navigation

The SCADA Report Automation application provides a sidebar navigation menu that enables users to access the available reporting and configuration pages.

### 4.1 Default Landing Page

Upon opening the application, the **Report** page is displayed by default. The sidebar navigation menu provides access to the remaining application features.

### 4.2 Navigation Menu

| S.No. | Page | Description |
|---|---|---|
| 1 | Report | Provides general report generation functionality. |
| 2 | DGR Report | Provides DGR report generation functionality. |
| 3 | Pre-configured Reports | Provides access to pre-configured reporting functionality. |
| 4 | Zero-String Report | Provides reporting functionality for zero-string conditions. |
| 5 | Inverter Data Report | Provides reporting functionality for inverter data. |
| 6 | Tracker Angle Report | Provides reporting functionality for tracker angle data. |
| 7 | Email Configuration | Provides access to email-related configuration settings. |

### 4.3 Navigating Between Pages

1. Locate the sidebar navigation menu.
2. Select the required page from the available menu options.
3. The application displays the corresponding page.
4. Use the available fields, controls, and actions to perform the required operation.

### 4.4 Summary

The sidebar navigation menu provides a centralized interface for accessing the application's reporting and configuration features. Each page provides dedicated functionality, which is described in detail in the subsequent sections of this guide.

## 5. Report

### 5.1 Overview

The Report page is the primary interface for generating customized historical and instantaneous reports from equipment data stored in metrics servers. Users select equipment, identifiers and SCADA tags, configure report parameters, preview results and download reports in Excel format.

### 5.2 User Interface

![Report Page](docs/images/report-page.png)

*Figure 1: Report page – Equipment selection and report configuration interface.*

| Component | Description |
|---|---|
| Historian / Instantaneous | Selects the data retrieval mode. |
| Equipment Type | Lists available equipment types. |
| Equipment Identifier | Selects identifiers associated with the equipment type. |
| Selected Equipment | Displays selected identifiers and their count. |
| Advanced Search | Provides additional tag search functionality. |
| Available Tags – Direct Selection | Displays available tags and their count. |
| Search Tags | Searches available tags. |
| Add All / Deselect All | Selects all previewed tags or clears the tag selection. |
| Preview – Select Tags | Allows individual tag selection. |
| From Date / To Date | Defines the historical date and time range. |
| Time Interval | Specifies the historical data interval. |
| Function | Selects the historical data retrieval or aggregation function. |
| Save Selection / Load Selection | Provides selection-saving and loading functionality. |
| View Scheduled Tasks | Provides access to scheduled tasks. |
| Generate Report | Initiates report generation. |
| Download Excel | Downloads the generated report. |

### 5.3 Report Modes

Use the toggle buttons in the upper-right corner to switch between modes.

- **Historian:** Retrieves previously recorded equipment data for a specified date and time range, interval and function.
- **Instantaneous:** Retrieves instantaneous equipment values without requiring a time interval.

| Parameter | Historian | Instantaneous |
|---|---|---|
| Data type | Historical | Instantaneous |
| Equipment and tag selection | Required | Required |
| Time interval | Required | Not required |
| Purpose | Historical performance analysis | Current equipment monitoring |

### 5.4 Equipment Selection

Available equipment types are retrieved automatically when the Report page loads.

1. Navigate to the **Report** page.
2. Open the **Equipment Type** dropdown.
3. Select the required equipment type.
4. Proceed to **Equipment Identifier**.

### 5.5 Equipment Identifier Selection

An equipment identifier is a unique reference used to identify equipment or equipment groups of a particular type. Identifiers are determined on the client side using pattern-matching rules or explicitly provided identifiers.

#### 5.5.1 Individual Identifier Selection

1. Open the **Equipment Identifier** dropdown.
2. Search for the required identifier, if necessary.
3. Select one or more identifiers.

The selected identifiers and their count appear in **Selected Equipment**.

#### 5.5.2 Selecting All Equipment Identifiers

1. Open the **Equipment Identifier** dropdown.
2. Select the **All** checkbox to include all available identifiers for the selected equipment type.
3. Review the corresponding tags in the preview section.

#### 5.5.3 Grouping Equipment Identifiers

1. Open the **Equipment Identifier** dropdown.
2. Enable the **Group** checkbox.
3. Specify the number of identifiers per group.
4. Select the required group to display its associated tags.

For example, 10 identifiers with a group size of 2 produce 5 groups:

| Group | Identifiers |
|---|---|
| 1 | Identifier 1, Identifier 2 |
| 2 | Identifier 3, Identifier 4 |
| 3 | Identifier 5, Identifier 6 |
| 4 | Identifier 7, Identifier 8 |
| 5 | Identifier 9, Identifier 10 |

### 5.6 Tag Selection

A SCADA tag represents an equipment data point, such as a measurement, operating status, position value or setpoint. Associated tags appear under **Preview – Select Tags** after equipment selection. The available tag count is displayed above the list.

#### 5.6.1 Searching Tags

Enter search text in **Search Tags**, review matching tags and select the required records.

#### 5.6.2 Selecting Individual Tags

Select the checkbox beside each required tag in the preview. Selected tags are included in the report generation request.

#### 5.6.3 Selecting All Tags

When tags become available, **Add All** is enabled. Click it to select all tags in the preview.

#### 5.6.4 Clearing Tag Selection

Click **Deselect All** to clear the current tag selection.

### 5.7 Advanced Search

*Pending detailed functionality and configuration instructions.*

### 5.8 Report Parameters

#### 5.8.1 From Date and To Date

Select the starting date and time in **From Date** and the ending date and time in **To Date** to define the historical data retrieval range.

#### 5.8.2 Time Interval

Select the required interval from the **Time Interval** dropdown. Available intervals start from one minute. Instantaneous mode does not require a time interval.

#### 5.8.3 Function

| Function | Description |
|---|---|
| Last | Retrieves the last recorded value for the corresponding interval. |
| Average | Retrieves the average of recorded values for the corresponding interval. |

### 5.9 Report Generation

**Generate Report** becomes enabled once the required inputs are configured.

#### 5.9.1 Generating a Historian Report

1. Select **Historian** mode.
2. Select the equipment type and required identifiers.
3. Select the required SCADA tags.
4. Configure **From Date** and **To Date**.
5. Select **Time Interval** and **Function**.
6. Click **Generate Report**.
7. Wait for completion and review the report displayed in the application.

#### 5.9.2 Generating an Instantaneous Report

1. Select **Instantaneous** mode.
2. Select the equipment type, identifiers and required tags.
3. Click **Generate Report** once the required inputs are configured.
4. Review the generated report.

#### 5.9.3 Report Preview

For Historian reports, selected tags are represented as columns and configured time intervals as rows. Each cell displays the retrieved or aggregated value.

| Timestamp | Tag 1 | Tag 2 | Tag 3 |
|---|---:|---:|---:|
| 09:00 | 120 | 230 | 45 |
| 09:01 | 125 | 235 | 46 |
| 09:02 | 128 | 232 | 47 |

*Illustrative values only; not actual equipment data.*

### 5.10 Downloading Reports

1. Generate the required report.
2. Wait for report generation to complete.
3. Review the report preview.
4. Click **Download Excel** to download the report as an Excel file.

#### 5.10.1 Filtering Report Data

The **Filter Data** functionality allows users to filter the generated report based on a specified numerical condition. After downloading the generated report, the **Filter Data** button becomes available above the report data table.

Clicking this button opens a configuration dialog containing the following fields:

| Field | Description |
|---|---|
| Operator | Specifies the comparison condition to apply to the report data. |
| Value | Specifies the numerical value against which equipment data is compared. |

##### Supported Filter Operators

| Operator | Description | Example |
|---|---|---|
| `=` | Equal to | Values equal to 100 |
| `<=` | Less than or equal to | Values less than or equal to 100 |
| `>=` | Greater than or equal to | Values greater than or equal to 100 |
| `<` | Less than | Values below 100 |
| `>` | Greater than | Values above 100 |

##### How to Filter Report Data

1. Generate the required report.
2. Click **Download Excel** to download the generated report.
3. Click **Filter Data** above the report data table.
4. Select the required comparison operator from the **Operator** dropdown.
5. Enter the required numerical value in the **Value** field.
6. Apply the configured filter.
7. Review the filtered data displayed in the report table.

##### Example

To identify equipment values below a specified threshold, select the **Less than (`<`)** operator and enter `50` in the **Value** field. Upon applying the filter, the report table displays tag data that satisfies the specified condition.

##### Expected Output

The report data table is updated to display tag data that satisfies the configured comparison condition. This functionality supports equipment performance analysis and fault investigation.

### 5.11 Save and Load Selection

The **Save and Load Selection** feature allows users to save the currently selected Equipment Type, Identifier, and Tags for future report generation. This eliminates the need to manually select the same equipment and tags each time a report is generated.

Users can save, load, and delete selections as required.

#### 5.11.1 Saving a Selection

To save the current selection, follow the steps below:

1. Click the **Save Selection** button.
2. Enter a preferred name for the selection.
3. Click **Save** to save the selection.

The saved selection can be reused for future report generation.

#### 5.11.2 Loading a Selection

To load a previously saved selection, follow the steps below:

1. Click the **Load Selection** button.
2. Select the desired selection from the list of saved selections.
3. Click **Apply** to load the selection.

The previously saved Equipment Type, Identifier, and Tags are applied to the current selection.

#### 5.11.3 Deleting a Selection

To delete an existing saved selection, follow the steps below:

1. Click the **Load Selection** button.
2. Locate the selection you want to delete.
3. Click the **Delete (Bin)** icon located on the right side of the corresponding selection.
4. Click **Delete** to confirm the deletion.

The deleted selection is removed from the list of saved selections.
### 5.12 View and Create Scheduled Tasks

The **Scheduled Tasks** feature allows users to automate report generation by configuring equipment selections, report parameters, and a scheduled date and time.

Reports can be scheduled to run once or at recurring intervals, such as daily, weekly, or monthly. Users can also configure email delivery to send the generated reports to specified recipients.

Additionally, users can view pending and completed scheduled tasks within a specified date range.

#### 5.12.1 Creating a Scheduled Task

The **Create New Scheduled Task** window allows users to configure task information, equipment selections, report parameters, and email delivery options.

##### Task Information

| Field | Description |
|---|---|
| Task Name | Enter a name to identify the scheduled task. |
| Scheduled Date & Time | Specify the date and time at which the report should be generated. The scheduled time must be at least 30 minutes from the current time. |
| Recurrence Type | Specify how frequently the report should be generated. |
| Report folder on backend computer or shared drive | Specify an existing absolute folder path accessible to the backend computer where the generated report will be stored. |
| Send report via email | Enable this option to send the generated report to the specified email recipients. |

**Note:** Fields marked with an asterisk (*) are mandatory.

##### Recurrence Types

| Recurrence Type | Description |
|---|---|
| One Time | Generates the report once at the specified date and time. |
| Daily | Generates the report every day based on the configured schedule. |
| Weekly | Generates the report every week based on the configured schedule. |
| Monthly | Generates the report every month based on the configured schedule. |

##### Report Configuration

The report configuration section allows users to specify the equipment, tags, and data retrieval parameters required for report generation.

| Field | Description |
|---|---|
| Report Type | Select either Historian or Instantaneous based on the report requirement. |
| Equipment Type | Select the required equipment type. |
| Equipment Identifier | Select the required equipment identifier. |
| Advanced Search | Search and filter tags using advanced search conditions. |
| Available Tags - Direct Selection | Displays the available tags for selection. |
| Search tags | Search for specific tags from the available tags list. |
| Add All | Select all available tags. |
| Deselect All | Remove the current tag selections. |
| From Date | Specify the start date and time for Historian data retrieval. |
| To Date | Specify the end date and time for Historian data retrieval. |
| Time Interval | Specify the interval for Historian data retrieval. |
| Function | Select the required data retrieval function. |
| Load Selection | Load a previously saved equipment and tag selection. |

##### Steps to Create a Scheduled Task

1. Open the **Scheduled Tasks** window.
2. Open the **Create New Scheduled Task** window.
3. Enter a suitable **Task Name**.
4. Select the **Scheduled Date & Time**.
5. Select the required **Recurrence Type**.
6. Enter the report folder path where the generated report should be stored.
7. Enable **Send report via email** and provide the recipient details, if email delivery is required.
8. Select the report type (**Historian** or **Instantaneous**).
9. Select the required **Equipment Type** and **Equipment Identifier**.
10. Select the required tags using direct selection or **Advanced Search**. Alternatively, use **Load Selection** to reuse a previously saved selection.
11. Configure the **From Date**, **To Date**, **Time Interval**, and **Function** for Historian reports.
12. Click **Schedule Task** to create the scheduled task.

Once the task is successfully scheduled, the report will be generated according to the configured date, time, and recurrence type.

#### 5.12.2 Configuring the Report Storage Location

The generated report is stored in the folder specified in the **Report folder on backend computer or shared drive** field.

The specified folder must already exist and be accessible to the backend computer.

| Storage Type | Example Path |
|---|---|
| Local folder on the backend computer | `C:\Reports` |
| Shared network folder | `\\server\share\reports` |

**Note:** The folder path refers to a location accessible to the backend computer, not necessarily the computer from which the user accesses the application.

#### 5.12.3 Configuring Email Delivery

Users can configure scheduled reports to be sent via email.

1. Select the **Send report via email** checkbox in the Task Information section.
2. Enter the required email recipient details.
3. Complete the remaining task and report configuration.
4. Click **Schedule Task**.

When the scheduled report is generated successfully, it is sent to the configured email recipients, provided the email service is configured and available.

##### 5.12.3.1 Adding a New Email Recipient

To add a new email recipient, follow the steps below:

1. Enable the **Send report via email** checkbox in the Task Information section.
2. Click **Select Email Recipients**.
3. Click **Add Recipients** to add a new recipient.
4. Enter the required recipient details:

| Field | Description |
|---|---|
| Email | Enter the email address of the recipient. |
| Recipient Name | Enter the name of the recipient. |
| Active | Enable this checkbox to mark the recipient as an active user within the organization. |

5. Click **Add** to save the recipient.

The newly added recipient will be available in the recipient list for selection.

##### 5.12.3.2 Selecting Email Recipients

Users can select one or more existing recipients to receive the generated report.

1. Enable the **Send report via email** checkbox.
2. Click **Select Email Recipients**.
3. Locate the required recipients in the list.
4. Select the checkbox next to each recipient you want to include.
5. Click **Confirm Selection** to confirm the selected recipients.

The selected recipients will be configured to receive the generated report upon successful execution of the scheduled task.

##### 5.12.3.3 Sending a Test Email

The test email feature allows users to verify email delivery before scheduling a report.

1. Click **Select Email Recipients**.
2. Locate the recipient to whom you want to send a test email.
3. Click the **Send** icon next to the corresponding recipient.
4. Verify whether the test email has been received at the specified email address.

##### 5.12.3.4 Editing an Email Recipient

To modify the details of an existing recipient, follow the steps below:

1. Click **Select Email Recipients**.
2. Locate the recipient you want to modify.
3. Click the **Edit** icon next to the corresponding recipient.
4. Update the required recipient details.
5. Save the updated recipient details.

##### 5.12.3.5 Deleting an Email Recipient

To remove an existing recipient, follow the steps below:

1. Click **Select Email Recipients**.
2. Locate the recipient you want to delete.
3. Click the **Delete (Bin)** icon next to the corresponding recipient.

##### Important Considerations

- Ensure that the recipient email addresses are entered correctly.
- Ensure that the required recipients are selected before clicking **Confirm Selection**.
- It is recommended to send a test email before scheduling a report to verify email delivery.
- Ensure that the email service is properly configured before enabling email delivery for scheduled reports.

#### 5.12.4 Loading a Saved Selection

Users can reuse previously saved equipment and tag selections while creating a scheduled task.

1. Click the **Load Selection** button.
2. Select the required saved selection.
3. Click **Apply**.
4. Complete the remaining scheduling and report configuration details.

For more information about saved selections, refer to **Section 5.11 – Save and Load Selection**.

#### 5.12.5 Viewing Scheduled Tasks

The Scheduled Tasks feature allows users to view and monitor previously created tasks based on their status and a specified date range.

| Task Status | Description |
|---|---|
| Pending | Displays scheduled tasks that are awaiting execution. |
| Completed | Displays scheduled tasks that have completed execution. |

To view scheduled tasks:

1. Open the **Scheduled Tasks** window.
2. Specify the required From and To dates.
3. View the pending or completed tasks within the specified date range.

#### 5.12.6 Important Considerations

- The scheduled date and time must be at least 30 minutes from the current time.
- All mandatory fields must be completed before scheduling a task.
- The report storage folder must exist and be accessible to the backend computer.
- Ensure that the correct equipment, tags, and report parameters are selected before scheduling.
- Ensure that the recipient details are correct when email delivery is enabled.
- Select the appropriate recurrence type based on the report generation requirement.


### 5.13 Limitations and Important Notes

Microsoft Excel supports a maximum of 16,384 columns per worksheet. The application displays an error when the selected tag count exceeds its supported limit. Additional columns, such as timestamps, must also be accounted for in the worksheet limit. The exact application validation threshold remains to be confirmed.

To resolve the error, reduce the selected tag count, select fewer equipment identifiers or generate separate reports using smaller tag selections.

### 5.14 Summary

The Report page enables customized historical and instantaneous reporting through equipment and tag selection, configurable historical data parameters, tabular report previews and Excel downloads. Equipment grouping and bulk tag selection simplify configuration for large equipment datasets. Numerical filtering allows users to focus on report data that satisfies specified comparison conditions.


## 6. DGR Report

### 6.1 Overview

The **DGR Report** page allows users to generate energy generation reports for equipment. Users can generate reports for a selected day or month, include operational log entries and major outstanding defects, and generate reports in Excel or PDF format.

The page also provides options to view recently generated reports and configure automatic report generation using the report scheduler.

### 6.2 User Interface

The **Report Configuration** section contains the controls for selecting the reporting period, generating reports, viewing generated reports, and configuring the scheduler.

![DGR Report Page](docs/images/dgr-report-page.png)

*Figure: DGR Report page – Report configuration and generation controls.*

### 6.3 Field and Component Description

| Field / Component | Description |
| --- | --- |
| **Config** | Opens the DGR Report Configuration modal to configure the report scheduler. |
| **View Generated Reports** | Displays reports generated within the last seven days. |
| **Recurrence** | Specifies the reporting period: Daily or Monthly. |
| **Report Date** | Allows the user to select a past date for a daily report. For Monthly recurrence, select the required month using the period selection control. |
| **Generate DGR Report** | Opens the Enter Log Sheet & Major Defects (Excel) modal before generating the Excel report. |
| **Generate PDF** | Allows the user to generate a PDF report. |

### 6.4 How to Use

#### 6.4.1 Selecting the Reporting Period

1. Navigate to the **DGR Report** page.
2. Open the **Recurrence** drop-down.
3. Select one of the following options:
   - **Daily** – Generate a report for a selected day.
   - **Monthly** – Generate a report for a selected month.
4. If Daily is selected, choose the required past date in the **Report Date** field.
5. If Monthly is selected, choose the required month.
6. Click **Generate DGR Report** to open the **Enter Log Sheet & Major Defects (Excel)** modal.

#### 6.4.2 Entering Log Sheet and Major Outstanding Defects

The **Enter Log Sheet & Major Defects (Excel)** modal allows users to include operational events and outstanding equipment defects in the generated Excel report. The information entered in these tables is included in the **DOR sheet** of the report.

![Enter Log Sheet and Major Defects Modal](docs/images/dgr-log-sheet-major-defects.png)

*Figure: Enter Log Sheet & Major Defects (Excel) modal – Operational log and outstanding defect entry tables.*

##### Log Sheet

The **Log Sheet** section allows users to record operational events with their start and end times, descriptions, and remarks.

| Field / Component | Description |
| --- | --- |
| **Start Time** | Start time of the operational event. |
| **End Time** | End time of the operational event. |
| **Description** | Description of the operational event. |
| **Remark** | Additional information or observations about the event. |
| **+ Add Row** | Adds a new log sheet entry. |
| **Remove** | Removes the corresponding row when enabled. |

**Steps to add a log sheet entry:**

1. Select the **Start Time** and **End Time** of the event.
2. Enter the event details in the **Description** field.
3. Enter any relevant information in the **Remark** field.
4. Click **+ Add Row** to add another entry, if required.
5. Click **Remove** against an entry to remove it, when the action is enabled.

##### Major Outstanding Defects

The **Major Outstanding Defects** section allows users to record major equipment defects that remain outstanding.

| Field / Component | Description |
| --- | --- |
| **Start Time** | Time at which the defect started or was recorded. |
| **Description** | Description of the outstanding defect. |
| **Remark** | Additional information or observations about the defect. |
| **+ Add Row** | Adds a new outstanding defect entry. |
| **Remove** | Removes the corresponding row when enabled. |

**Steps to add an outstanding defect:**

1. Select the **Start Time**.
2. Enter the defect details in the **Description** field.
3. Enter relevant information in the **Remark** field.
4. Click **+ Add Row** to record additional defects, if required.
5. Click **Remove** against an entry to remove it, when the action is enabled.

> **Note:** Unlike the Log Sheet, the Major Outstanding Defects section does not contain an End Time field.

#### 6.4.3 Generating the Excel Report

1. Review the entries in the **Log Sheet** and **Major Outstanding Defects** sections.
2. Click **Generate Excel** to generate the DGR Excel report for the selected reporting period.

Click **Cancel** or the close (X) icon to close the modal without proceeding with Excel generation.

#### 6.4.4 Generating the PDF Report

1. After generating the Excel report, return to the **Report Configuration** section.
2. Click **Generate PDF** to generate the PDF report.

#### 6.4.5 Viewing Generated Reports

1. Navigate to the **DGR Report** page.
2. Click **View Generated Reports**.
3. View the reports generated within the last seven days.

#### 6.4.6 Configuring the DGR Report Scheduler

The report scheduler allows users to configure automatic report generation at a selected execution time, either every day or on specific days of the week.

Click the **Config** button (gear icon) to open the **DGR Report Configuration** modal.

![DGR Report Configuration Modal](docs/images/dgr-report-configuration.png)

*Figure: DGR Report Configuration modal – Scheduler status, execution time, and schedule frequency.*

| Field / Component | Description |
| --- | --- |
| **Enabled / Disabled** | Toggle used to activate or deactivate the report scheduler. |
| **Execution Time** | Specifies the time at which the scheduled report is generated. |
| **Schedule Frequency** | Specifies whether the report is generated every day or on selected days. |
| **Everyday** | Schedules report generation every day at the selected execution time. |
| **Specific Days** | Schedules report generation on selected days of the week, from Monday to Sunday. |
| **Cancel** | Closes the configuration modal without proceeding with Save. |
| **Save** | Saves the scheduler configuration when enabled. |

##### Enabling or Disabling the Scheduler

1. Click **Config** to open the configuration modal.
2. Use the scheduler toggle to enable or disable the scheduler.
3. When disabling an active scheduler, review the confirmation prompt.
4. Click **Disable** to confirm deactivation or **Keep Enabled** to retain the active scheduler.

##### Configuring Everyday Report Generation

1. Ensure that the report scheduler is enabled.
2. Under **Execution Time**, select the required report generation time.
3. Under **Schedule Frequency**, select **Everyday**.
4. Click **Save** to save the configuration.

**Example:** Selecting 12:10 AM as the execution time and Everyday as the schedule frequency schedules report generation every day at 12:10 AM.

##### Configuring Report Generation on Specific Days

1. Ensure that the report scheduler is enabled.
2. Under **Execution Time**, select the required report generation time.
3. Under **Schedule Frequency**, select **Specific Days**.
4. Select the required days from Monday to Sunday.
5. Click **Save** to save the configuration.

**Example:** Selecting Monday, Wednesday, and Friday with an execution time of 12:10 AM schedules report generation on those days at 12:10 AM.

### 6.5 Expected Output

| Operation | Expected Output |
| --- | --- |
| Daily report generation | Energy generation report for the selected day. |
| Monthly report generation | Energy generation report for the selected month. |
| Generate Excel | Excel report containing energy generation data and the entered log sheet and outstanding defect details in the DOR sheet. |
| Generate PDF | DGR report in PDF format. |
| View Generated Reports | Reports generated within the last seven days. |
| Scheduled report generation | Automatic report generation according to the enabled scheduler configuration. |

### 6.6 Important Notes

- The Report Date field supports past dates only for daily report generation.
- Log Sheet entries include both Start Time and End Time, whereas Major Outstanding Defects entries include only Start Time.
- Information entered in the two tables is included in the DOR sheet of the generated Excel report.
- Recurrence determines the reporting period, while Schedule Frequency determines when automatic report generation runs.
- Ensure the scheduler is enabled and the required execution time and frequency are configured for automatic report generation.
- View Generated Reports displays reports generated within the last seven days.

### 6.7 Summary

The DGR Report page allows users to generate daily and monthly energy generation reports, record operational events and outstanding defects, generate Excel and PDF reports, and view recently generated reports. Users can also configure automatic report generation every day or on specific days of the week.

### 6.8 Configuring Excel Sheet Metadata for New Equipment

When a new equipment type is added to the DGR report, the corresponding worksheet must be added to the Excel workbook template, and its metadata must be registered in the Excel sheet metadata JSON configuration.

This configuration defines the worksheet associated with each equipment type and the starting position for inserting equipment data into the worksheet.

#### 6.8.1 Metadata Field Description

| Field | Data Type | Description |
| --- | --- | --- |
| `equipmentType` | String | Identifier of the equipment type. |
| `sheetName` | String | Name of the worksheet in the Excel workbook template. The name must match the worksheet name exactly. |
| `dataInsertionRowStartIndex` | Integer | Zero-based row index from which equipment data is inserted. |
| `dataInsertionColStartIndex` | Integer | Zero-based column index from which equipment data is inserted. |

Both row and column indices start at `0`. For example, row index `1` and column index `0` correspond to cell **A2** in Excel.

#### 6.8.2 Existing Metadata Configuration

The following example shows the metadata configuration for WMS, PQM, inverter, and bay equipment.

```json
[
  {
    "equipmentType": "wms",
    "sheetName": "1MIN_WMS_RAW_DATA",
    "dataInsertionRowStartIndex": 1,
    "dataInsertionColStartIndex": 0
  },
  {
    "equipmentType": "pqm",
    "sheetName": "1MIN_PQM_RAW_DATA",
    "dataInsertionRowStartIndex": 1,
    "dataInsertionColStartIndex": 0
  },
  {
    "equipmentType": "inverter",
    "sheetName": "INVERTER AVAILABILITY",
    "dataInsertionRowStartIndex": 2,
    "dataInsertionColStartIndex": 1
  },
  {
    "equipmentType": "bay",
    "sheetName": "1MIN_BAY_RAW_DATA",
    "dataInsertionRowStartIndex": 0,
    "dataInsertionColStartIndex": 0
  }
]
```

| Equipment Type | Worksheet Name | Starting Cell |
| --- | --- | --- |
| `wms` | `1MIN_WMS_RAW_DATA` | A2 |
| `pqm` | `1MIN_PQM_RAW_DATA` | A2 |
| `inverter` | `INVERTER AVAILABILITY` | B3 |
| `bay` | `1MIN_BAY_RAW_DATA` | A1 |

#### 6.8.3 Adding Metadata for New Equipment

1. Open the DGR Excel workbook template.
2. Add a worksheet for the new equipment type.
3. Assign the worksheet name and prepare the required worksheet layout, including any headers.
4. Identify the cell from which equipment data should be inserted.
5. Open the Excel sheet metadata JSON configuration file (`DgrExcel.json`) located at the following path:

   ```text
   report_automation/report_automation_back_end/src/main/resources/excelSheetJson/DgrExcel.json
   ```
6. Add a new JSON object to the existing array with the equipment type, worksheet name, starting row index, and starting column index.
7. Verify that the equipment identifier matches the identifier used by the application and that the worksheet name matches the workbook template.
8. Save the updated workbook template and JSON configuration.
9. Generate a DGR Excel report using the updated configuration and verify that the equipment data appears in the intended worksheet and starting cell.

#### 6.8.4 Example: Adding a New Equipment Worksheet

For illustration, assume a new equipment type uses the identifier `new_equipment`, the worksheet name `NEW_EQUIPMENT_RAW_DATA`, and data insertion must begin at cell **B3**.

Add the following object to the existing JSON array:

```json
{
  "equipmentType": "new_equipment",
  "sheetName": "NEW_EQUIPMENT_RAW_DATA",
  "dataInsertionRowStartIndex": 2,
  "dataInsertionColStartIndex": 1
}
```

The equipment identifier and worksheet name in this example are illustrative placeholders. Replace them with the actual values used in the application and workbook template.

#### 6.8.5 Important Notes

- Preserve existing equipment metadata when adding a new entry.
- Separate JSON objects with commas and ensure the configuration remains valid JSON.
- Verify the insertion indices against the worksheet layout to avoid overwriting existing headers or template content.
- Adding worksheet metadata defines the worksheet mapping and insertion position; it does not establish that the application supports retrieving data for a new equipment type.
- The configuration file location and any reload or restart requirements depend on the application deployment and should be confirmed before applying changes.

#### 6.8.6 Excel Sheet Configuration Summary

To configure an additional equipment worksheet, update both the DGR Excel workbook template and the corresponding JSON metadata. Verify the worksheet name, equipment identifier, and zero-based insertion indices before generating and validating the report.

## 7. Pre-configured Reports

### 7.1 Overview

The **Pre-Configured Reports** page allows users to generate standard reports using predefined configurations. When the page is opened, the application automatically retrieves the available report details and displays them as report cards.

### 7.2 User Interface

![Pre-Configured Reports page](docs/images/pre-configured-reports.png)

*Pre-Configured Reports page with a single-sheet report selected.*

| Component | Description |
| --- | --- |
| Search reports... | Searches for reports by name. |
| Select Report Type | Displays the available report cards and report count. |
| Refresh Data | Retrieves the latest available report details. |
| Configure & Generate Report | Provides the configuration fields and controls for generating the selected report. |

### 7.3 Report Card Details

| Field or Component | Description |
| --- | --- |
| Report Name | Displays the name of the predefined report. |
| Category | Displays the report category, such as `daily-reports`. |
| Description | Provides a brief description of the report. |
| Equipment | Displays the configured equipment type. |
| Tags | Displays the number of configured parameters. |
| View | Control displayed next to the tag count. |
| Interval | Displays the configured interval for a single-sheet report. |
| Multi-Sheet | Indicates that the report contains multiple worksheets and displays their configured intervals. |
| Select Report | Selects the report for generation. |
| Selected | Indicates the currently selected report. |

### 7.4 Searching for Pre-configured Reports

1.  Navigate to **Pre-Configured Reports** from the application sidebar.
2.  Locate the **Search reports...** field at the top of the page.
3.  Enter the required report name.
4.  Locate the matching report from the displayed results.

### 7.5 Generating a Single-Sheet Report

#### 7.5.1 Configuration Fields

| Field | Description |
| --- | --- |
| From Date & Time | Specifies the start date and time of the reporting period. |
| To Date & Time | Specifies the end date and time of the reporting period. |
| Time Interval | Specifies the interval at which report data is required. |
| Generate Report | Generates the report using the selected configuration. |

#### 7.5.2 Steps to Generate a Report

1.  Locate the required single-sheet report under **Select Report Type**.
2.  Click **Select Report**. The selected report card is highlighted and the button changes to **Selected**.
3.  Under **Configure & Generate Report**, select the **From Date & Time**.
4.  Select the **To Date & Time**.
5.  Select the required interval from the **Time Interval** dropdown.
6.  Click **Generate Report** to generate the Excel report.

### 7.6 Generating a Multi-Sheet Report

A multi-sheet report generates multiple worksheets in an Excel workbook using predefined time intervals. The **Multi-Sheet Report Configuration** section displays the worksheet configurations for the selected report.

![Multi-sheet report configuration](docs/images/pre-configured-multi-sheet-report.png)

*Pre-Configured Reports page with a multi-sheet report selected.*

#### 7.6.1 Multi-Sheet Report Configuration

For example, the **DCB Daily Overview** report shown above is configured to generate two worksheets:

| Sheet | Configured Interval (report card) | Data Description |
| --- | --- | --- |
| minute | 1m | Minute aggregated data. |
| Hourly | 1h | Hourly aggregated data. |

The intervals are predefined for the multi-sheet report. A separate Time Interval dropdown is not displayed for this configuration.

#### 7.6.2 Steps to Generate a Multi-Sheet Report

1.  Locate a report marked **Multi-Sheet** under **Select Report Type**.
2.  Click **Select Report**.
3.  Select the **From Date & Time** and **To Date & Time** under **Configure & Generate Report**.
4.  Review the worksheet details under **Multi-Sheet Report Configuration**.
5.  Click **Generate Report** to generate the Excel workbook with the configured worksheets.

### 7.7 Excel Cell Limit

The estimated number of Excel cells must not exceed **7,000,000 (7 million)**.

If the estimated cell count exceeds this limit:

1.  Select a shorter reporting period by adjusting **From Date & Time** and **To Date & Time**.
2.  For single-sheet reports, select a larger, appropriate **Time Interval** to reduce the number of data points.
3.  For multi-sheet reports, reduce the reporting period because the intervals are predefined.
4.  Click **Generate Report** again using the revised configuration.

### 7.8 Refreshing Report Details

The **Refresh Data** button allows users to retrieve the latest available pre-configured report details.

1.  Navigate to the **Select Report Type** section.
2.  Click **Refresh Data**.
3.  Review the updated report list and select the required report.

### 7.9 Summary

The Pre-Configured Reports page simplifies report generation by providing predefined equipment, tag and report configurations. Users can search for reports, refresh the available report details, select a reporting period and generate single-sheet or multi-sheet Excel reports. The reporting period and applicable time interval should be selected within the supported Excel cell limit.


## 8. Zero-String Report

### 8.1 Overview

The **Zero String Report** page allows users to identify and analyze zero string values in equipment data. Users can select a configured equipment type and generate a report in Excel format.

### 8.2 User Interface

To access the page, click **Zero String Report** in the application navigation menu.

![Zero String Report page](docs/images/zero-string-report.png)

*Figure 8.1: Zero String Report page with the Equipment Type dropdown expanded.*

### 8.3 Field and Component Description

| Field / Component | Description |
| --- | --- |
| Refresh Data | Fetches the updated list of equipment types configured for the Zero String Report. |
| Equipment Type | Dropdown that lists the equipment types configured for zero string reporting. |
| Generate and Download Report Data | Generates and downloads the Excel report for the selected equipment type. |

### 8.4 How to Use

#### 8.4.1 Generate and Download a Zero String Report

1. Navigate to **Zero String Report** from the sidebar.
2. Open the **Equipment Type** dropdown under **Select Equipment Type**.
3. Select the required equipment type (for example, `PSS1` or `PSS2`).
4. Click **Generate and Download Report Data**.
5. Open the downloaded Excel file to review the report.

#### 8.4.2 Refresh Equipment Types

1. Click **Refresh Data** at the top-right corner of the page.
2. Open the **Equipment Type** dropdown to view the updated list of configured equipment types.

### 8.5 Expected Output

The application generates and downloads an Excel report containing zero string report data for the selected equipment type.

### 8.6 Important Notes

- Only equipment types configured for the Zero String Report are listed in the dropdown.
- Select the required equipment type before generating a report.
- Use **Refresh Data** to retrieve the updated equipment type list after configuration changes.

#### 8.6.1 Adding a New Equipment Type

This configuration procedure is intended for personnel with access to the backend application files.

1. Navigate to the following directory:

   ```text
   report_automation/report_automation_back_end/src/main/resources/zeroString/
   ```

2. Prepare a JSON file containing the equipment tags required for the Zero String Report.
3. Name the JSON file using the equipment name, followed by the `.json` extension.
4. Place the JSON file in the `zeroString` directory.
5. Open the **Zero String Report** page and click **Refresh Data**.
6. Open the **Equipment Type** dropdown and verify that the new equipment type is listed.

**Example:** To configure an equipment type named `PSS3`, use the following file path:

```text
report_automation/report_automation_back_end/src/main/resources/zeroString/PSS3.json
```

The `PSS3.json` file must contain the corresponding equipment tags in the format required by the application. Refer to an existing equipment configuration file for the required JSON structure.

### 8.7 Summary

The Zero String Report page provides a simple way to generate and download Excel reports for configured equipment types. Users can refresh the equipment list and select the required equipment type, while authorized configuration personnel can add new equipment types through backend JSON configuration files.

## 9. Inverter Data Report

### 9.1 Overview

The **Inverter Data Report** page allows users to generate and download detailed inverter data reports for a selected block. Users can specify a date and time range and a time interval to generate the report in Excel format.

To access this page, select **Inverter Data Report** from the left navigation menu.

### 9.2 User Interface

The page contains a **Report Parameters** section for configuring the report and a **Refresh** button for retrieving the updated block list.

![Inverter Data Report page](docs/images/inverter-data-report.png)

*Figure 9.1: Inverter Data Report page with report parameters and download controls.*

### 9.3 Field and Component Descriptions

| Field / Component | Description |
| --- | --- |
| **Refresh** | Fetches the updated list of blocks available for inverter data reporting. |
| **Block Name** | Dropdown used to select the block for which the report is required. The page indicates a block range from G001 to G240. |
| **From Date** | Specifies the starting date and time of the report period. |
| **To Date** | Specifies the ending date and time of the report period. |
| **Time Interval** | Dropdown used to select the reporting interval. The supported range is 1 minute to 24 hours. |
| **Download Report** | Generates and downloads the inverter data report in Excel format based on the selected parameters. |
| **Info** | Displays guidance on selecting report parameters and downloading the report. |

### 9.4 Generating and Downloading an Inverter Data Report

1. Select **Inverter Data Report** from the left navigation menu.
2. Open the **Block Name** dropdown and select the required block.
3. Select the starting date and time using the **From Date** field.
4. Select the ending date and time using the **To Date** field.
5. Open the **Time Interval** dropdown and select the required interval.
6. Review the selected report parameters.
7. Click **Download Report** to generate and download the Excel report.

#### 9.4.1 Practical Example

To generate an inverter data report for block G001 for a 24-hour period, use the following example parameters:

| Parameter | Example Value |
| --- | --- |
| Block Name | G001 |
| From Date | 01/12/2026 00:00 |
| To Date | 02/12/2026 00:00 |
| Time Interval | 1 minute |

After selecting these parameters, click **Download Report**.

### 9.5 Expected Output

The application generates and downloads an Excel report containing inverter data based on the selected block, date and time range, and time interval.

### 9.6 Refreshing the Block List and Important Notes

To retrieve the latest available block list:

1. Click **Refresh** in the upper-right corner of the page.
2. Open the **Block Name** dropdown to view the updated list.
3. Select the required block and configure the report parameters.

**Important Notes:**

- Select the correct block before generating the report.
- Ensure that the selected From Date and To Date represent the required reporting period, with the ending date and time later than the starting date and time.
- Select a time interval appropriate for the reporting requirement.
- Use **Refresh** when the block list needs to be updated.

### 9.7 Section Summary

The Inverter Data Report page enables users to download block-specific inverter data in Excel format. By selecting a block, specifying a date and time range, and choosing a time interval, users can generate reports according to their reporting requirements. The Refresh button retrieves the updated block list.


## 10. Tracker Angle Report

The **Tracker Angle Report** allows users to compare the absolute difference between current tracker values and generate a report based on a specified comparison operator and difference threshold.

### 10.1 Tracker Angle Report Interface

![Tracker Angle Report interface](docs/images/tracker-angle-report.png)

*Figure 10.1: Tracker Angle Report interface.*

The following table describes the components available on the Tracker Angle Report page.

| Field / Component | Description |
| --- | --- |
| **Comparison** | Dropdown used to select the comparison operator for evaluating the absolute difference between current tracker values. |
| **Difference Threshold** | Input field used to specify the threshold against which the absolute difference is compared. Decimal values such as `0.8` or `1.0` can be entered. |
| **Generate & Download Report** | Button used to generate and download the report based on the selected comparison operator and entered threshold. |

### 10.2 Comparison Operators

The comparison operator determines how the absolute difference is evaluated against the specified threshold.

| Operator | Description | Example (Threshold: `0.8`) |
| --- | --- | --- |
| `<` | Less than the threshold. | Absolute difference less than `0.8`. |
| `>` | Greater than the threshold. | Absolute difference greater than `0.8`. |
| `<=` | Less than or equal to the threshold. | Absolute difference less than or equal to `0.8`. |
| `>=` | Greater than or equal to the threshold. | Absolute difference greater than or equal to `0.8`. |

### 10.3 Generating and Downloading a Tracker Angle Report

1. Navigate to the **Tracker Angle Report** page.
2. Open the **Comparison** dropdown.
3. Select the required comparison operator (`<`, `>`, `<=`, or `>=`).
4. Enter the required decimal value in the **Difference Threshold** field (for example, `0.8` or `1.0`).
5. Click **Generate & Download Report** to generate and download the report using the specified criteria.

### 10.4 Practical Example

To generate a report for absolute differences greater than `0.8`, configure the following values:

| Field | Example Value |
| --- | --- |
| Comparison | `>` |
| Difference Threshold | `0.8` |

Click **Generate & Download Report**.

For example, an absolute difference of `1.0` satisfies the selected condition, whereas differences of `0.5` and `0.8` do not.

### 10.5 Summary

The Tracker Angle Report enables users to evaluate differences between current tracker values using a configurable comparison operator and decimal threshold. Users can generate and download the report directly from the Tracker Angle Report page.


## 11. DGR Email Configuration

The **DGR Email Configuration** page allows users to add and manage email recipients for DGR reports. Users can maintain recipient details, configure their active or inactive status, and view the number of active recipients.

### 11.1 Accessing DGR Email Configuration

1. Open the SCADA Report Automation application.
2. Select **Email Configuration** from the sidebar navigation menu.
3. The **DGR Email Configuration** page displays the configured email recipients and the active recipient count.

![DGR Email Configuration page](docs/images/dgr-email-configuration.webp)

*Figure 11.1: DGR Email Configuration page displaying the recipient list and active recipient count.*

### 11.2 Page Components

| Component | Description |
| --- | --- |
| **Add Email Recipient** | Opens the form for adding a new email recipient. |
| **Active Recipients** | Displays the number of active recipients out of the total configured recipients. |
| **Recipient Table** | Displays the details and status of configured email recipients. |

If no recipients have been added, the page displays a message prompting the user to click **Add Email Recipient**.

### 11.3 Adding an Email Recipient

Click **Add Email Recipient** to open the recipient configuration form.

#### 11.3.1 Form Fields and Controls

| Field / Control | Description |
| --- | --- |
| **Email Address** | Enter the email address of the recipient. |
| **Recipient Name** | Enter the name of the recipient. This field is optional. |
| **Active** | Enable the toggle to mark the recipient as active or disable it to mark the recipient as inactive. |
| **Save** | Saves the new email recipient. |
| **Cancel** | Cancels the operation without adding the recipient. |

#### 11.3.2 Steps to Add a Recipient

1. Click **Add Email Recipient**.
2. Enter the recipient's email address in the **Email Address** field.
3. Enter the **Recipient Name**, if required.
4. Enable the **Active** toggle to configure the recipient as active, or disable it to configure the recipient as inactive.
5. Click **Save** to add the recipient.
6. Review the recipient details in the recipient table.

To exit without adding the recipient, click **Cancel** instead of **Save**.

### 11.4 Understanding the Recipient Table

The recipient table displays the following information:

| Email Address | Recipient Name | Status | Created Date | Actions |
| --- | --- | --- | --- | --- |
| Configured email address | Name of the recipient, if provided | Active or Inactive | Date the recipient was created | Edit or Delete |

### 11.5 Managing Email Recipients

#### 11.5.1 Editing an Email Recipient

1. Locate the recipient in the recipient table.
2. Click the **Edit** action in the corresponding row.
3. Update the recipient details or active status as required.
4. Save the changes.

#### 11.5.2 Deleting an Email Recipient

1. Locate the recipient to be removed from the recipient table.
2. Click the **Delete** action in the corresponding row to remove the recipient.

### 11.6 Understanding Recipient Status and Active Recipient Count

| Status | Description |
| --- | --- |
| **Active** | The recipient is configured as active. |
| **Inactive** | The recipient is configured as inactive. |

The **Active Recipients** indicator displays the active recipient count in the format `Active Recipients: active count / total count`.

**Example:** If three recipients are configured and two are active, the indicator displays `Active Recipients: 2 / 3`.

When no recipients are configured, the indicator displays `Active Recipients: 0 / 0`.

### 11.7 Section Summary

The DGR Email Configuration page provides a central interface for adding, editing, and deleting DGR email recipients. Users can configure recipient status, maintain recipient information, and monitor the active recipient count.

## 12. Troubleshooting and Common Issues

<!-- To be documented after application details are confirmed. -->

## 13. Frequently Asked Questions

<!-- To be documented after application details are confirmed. -->

## 14. Glossary

<!-- To be documented after application details are confirmed. -->

## 15. Support and Contact Information

<!-- To be documented after application details are confirmed. -->

