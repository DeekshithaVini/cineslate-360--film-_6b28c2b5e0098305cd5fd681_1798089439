# CineSlate 360 – Film Production Scheduling & Crew Command Center

CineSlate 360 is a Salesforce-based application designed to help film production teams organize and manage production information in one centralized place. It brings together film details, budgets, expenses, crew members, crew assignments, production locations, shoot days, and call sheets.

The project demonstrates how Salesforce configuration and development capabilities can be used to support production coordination, financial tracking, and schedule management.

## Project Objectives

- Centralize film production information in Salesforce.
- Manage films, budgets, expenses, crew, locations, and shoot schedules.
- Connect production records using master-detail and lookup relationships.
- Provide user-facing screens for day-to-day production coordination.
- Apply Salesforce security concepts such as profiles, permission sets, and sharing settings.
- Design automation for schedule changes and expense approvals.
- Explore Apex triggers and Lightning Web Components (LWC) for custom business logic and interfaces.
- Present production information through reports, dashboards, and calendar views.

## Key Modules

### 1. Film Management
Stores the main information about each film or production and acts as the central record for related production information.

### 2. Budget and Expense Management
Maintains film budgets and records individual production expenses. Expense approval status can be used to support financial review.

### 3. Crew Management and Assignments
Stores crew member information and connects crew members to scheduled shoot days through crew assignment records.

### 4. Shoot Scheduling and Calendar
Organizes shoot days by date and production location. The calendar view provides a time-based overview of scheduled production activities.

### 5. Call Sheet Management
Maintains shooting and reporting instructions associated with a shoot day. Schedule changes can be used to identify call sheets that need revision.

### 6. Production Location Management
Stores filming location information that can be reused across shoot days.

### 7. Reports and Dashboard
The project includes dashboard metrics such as:

- Total Budget
- Total Expenses
- Remaining Budget
- Expenses by Category
- Pending Approvals
- Shoot Days by Location
- Crew per Film

## Salesforce Data Model

The project uses the following eight core custom objects:

| Custom Object | Purpose |
|---|---|
| Film | Stores the main film or production information. |
| Budget | Maintains the financial allocation associated with a film. |
| Expense | Records individual production expenses and approval status. |
| Crew Member | Stores crew details, department, role, and availability information. |
| Crew Assignment | Connects a crew member to a shoot day and assigned role. |
| Production Location | Stores locations used for filming. |
| Shoot Day | Represents a scheduled production day, including date and location. |
| Call Sheet | Stores reporting and shooting instructions for a shoot day. |

### Main Relationships

- Film → Budget: Master-detail relationship.
- Budget → Expense: Master-detail relationship.
- Shoot Day → Crew Assignment: Master-detail relationship.
- Crew Assignment → Crew Member: Lookup relationship.
- Shoot Day → Film: Relationship to the parent film.
- Shoot Day → Production Location: Lookup relationship.
- Call Sheet → Shoot Day: Associated in the project design.

## Technologies Used

- Salesforce Platform
- Salesforce Lightning Experience
- Salesforce Custom Objects and Fields
- Master-Detail and Lookup Relationships
- Profiles, Permission Sets, and Sharing Settings
- Salesforce Flow Builder
- Approval Processes
- Apex and SOQL
- Lightning Web Components (LWC)
- Salesforce Reports and Dashboards

## Automation and Development

### Schedule Update Automation
When a shoot date, call time, or location changes, related call sheets can be identified and marked as needing revision. A notification to the film owner is also part of the documented design.

### Expense Approval
The documented approval entry criteria are:
- Approval Status is `Draft`.
- Expense Amount is greater than zero.

Eligible expenses can be submitted for review and approved or rejected through the approval process.

### Expense Budget Calculation
The proposed Apex logic recalculates committed expenses for affected budgets when expense records are inserted, updated, deleted, or undeleted. Rejected expenses are excluded from the committed total.

### Crew Allocation Validation
The proposed Apex logic checks for duplicate active bookings for the same crew member on the same shoot date and recalculates crew counts when assignments change.

### Lightning Web Component Calendar
The technical design describes a calendar interface for viewing and managing shoot days, including date navigation and drag-and-drop scheduling.

## Application Screenshots

Add screenshots of the application to a folder named `screenshots` in your repository.

Example:

```markdown
![CineSlate 360 Dashboard](screenshots/dashboard.png)
![Crew Management](screenshots/crew-management.png)
![Shoot Calendar](screenshots/shoot-calendar.png)
![Finance and Expenses](screenshots/finance-expenses.png)
```

Replace the example image paths with your actual screenshot filenames.

## Setup and Usage

This project is designed to run on the Salesforce Platform.

1. Sign in to your Salesforce Developer Edition org.
2. Open Setup and review the custom objects, fields, and relationships required by the project.
3. Configure the required profiles, permission sets, and sharing settings.
4. Add or deploy the project components available in this repository.
5. Configure and activate the required Flows and approval process.
6. Deploy Apex classes, triggers, and LWC components if they are included in the repository.
7. Run Apex tests and validate the application using sample records.
8. Check that reports and dashboard metrics match the underlying Salesforce records.

The exact deployment steps depend on the Salesforce metadata and source files included in the repository.

## Testing Checklist

- Creation and update of the main production records.
- Master-detail and lookup relationships.
- User access through profiles and permission sets.
- Record visibility and sharing behavior.
- Call-sheet revision behavior after schedule changes.
- Expense approval for eligible records.
- Budget totals after expense insert, update, delete, and undelete.
- Duplicate crew booking validation.
- Apex test execution and code coverage.
- Calendar behavior and persistence of schedule changes.
- Dashboard totals against source records and reports.

## Future Enhancements

- Complete and validate schedule-change Flow automation and notifications.
- Complete and test the expense approval process.
- Deploy and test Apex trigger and handler logic.
- Add bulk-focused Apex unit tests and document test results.
- Deploy and validate the interactive LWC calendar.
- Reconcile dashboard metrics with Salesforce reports and records.
- Improve validation messages and production analytics.
- Add audit tracking for important schedule and finance changes.

## Project Outcome

CineSlate 360 provides a structured Salesforce foundation for coordinating film production information. It demonstrates the use of Salesforce data modeling, relationships, security, user interfaces, reports, dashboards, and development concepts in a practical project scenario.

## References

- [Salesforce Help](https://help.salesforce.com/)
- [Salesforce Apex Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/)
- [Lightning Web Components Developer Guide](https://developer.salesforce.com/docs/platform/lwc/guide)
- [Salesforce Flow Builder](https://help.salesforce.com/s/articleView?id=platform.flow.htm&type=5)

---

**Project:** CineSlate 360 – Film Production Scheduling & Crew Command Center  
**Platform:** Salesforce
