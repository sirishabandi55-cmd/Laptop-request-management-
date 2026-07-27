# Laptop Request Management | ServiceNow

## Project Overview

The Laptop Request Management project is a ServiceNow Service Catalog application developed to automate the laptop request process for employees. Users can submit laptop requests by selecting the required specifications and providing a business justification. The application includes dynamic form behavior using Catalog UI Policies and validation using Catalog Client Scripts.

---

## Objectives

- Automate the employee laptop request process.
- Collect laptop configuration requirements.
- Improve request accuracy through validation.
- Demonstrate ServiceNow Service Catalog development skills.

---

## Features

- Service Catalog Item
- Scoped Application
- Catalog Variables
- Catalog UI Policy
- Catalog Client Script
- Update Set Management
- Service Portal Request Submission

---

## Technologies Used

- ServiceNow
- Service Catalog
- Scoped Application
- Catalog Variables
- Catalog UI Policy
- Catalog Client Script
- Update Sets
- Service Portal

---

## Catalog Item

**Name:** Laptop Request

**Purpose:**
Allows employees to request a laptop for official business use.

---

## Variables Used

| Variable | Type |
|----------|------|
| Employee Name | Reference (User) |
| Department | Reference |
| Laptop Type | Select Box |
| RAM | Select Box |
| Storage | Select Box |
| Operating System | Select Box |
| Required Date | Date |
| Business Justification | Multi Line Text |
| Need Accessories | Yes/No |
| Accessories | Multiple Choice |

---

## Catalog UI Policy

### Functionality

When **Need Accessories = Yes**

- Displays the Accessories field.
- Makes the Accessories field mandatory.

---

## Catalog Client Script

### Validation

- Prevents users from selecting a past date in the **Required Date** field.
- Displays an error message if a past date is selected.

---

## Testing

The following scenarios were tested successfully:

- Catalog item opens correctly.
- All variables are displayed.
- UI Policy works as expected.
- Client Script validates the required date.
- Laptop request is submitted successfully.
- Request number is generated after submission.

---

## Project Workflow

1. Employee opens the Service Catalog.
2. Selects the Laptop Request catalog item.
3. Enters employee and laptop details.
4. Selects whether accessories are required.
5. If accessories are needed, additional options become visible.
6. Required Date is validated.
7. Employee submits the request.
8. ServiceNow generates a Request Number (REQ).

---

## Project Structure

- Scoped Application
- Service Catalog Item
- Catalog Variables
- Catalog UI Policy
- Catalog Client Script
- Update Set

---

## Skills Demonstrated

- ServiceNow Administration
- Service Catalog Development
- Scoped Application Development
- Catalog Variable Configuration
- Catalog UI Policies
- Catalog Client Scripts
- Form Validation
- Update Set Management

---

## Future Enhancements

- Approval Workflow using Flow Designer
- Email Notifications
- Asset Allocation
- Manager Approval
- Automatic Task Creation
- Reporting and Dashboards

---

## Author

**Sirisha Bandi**

ServiceNow Developer
