## Introduction

### Product Description

IE Bank Corp is enhancing its bank account management system with an upgrade designed to introduce new features that improve user experience and streamline data management capabilities of the system.

### Why the Software is Being Developed

The primary goal of this upgrade is to improve the bank's account management capabilities by incorporating a "country" field into the account creation and administration processes. This addition aims to boost data accuracy and organization, facilitating better reporting and categorization. Additionally, the revamped homepage being implemented into the frontend of the system will serve as the central access point for users, enhancing both accessibility and navigation within the application. The upgrade also aims to allow the system the capabilities to deploy automatically, deploy to multiple testing environments before deploying to production, and have code protection practices implemented.

### Key Features and Capabilities

1. “Country” Field Addition to Database: The system will now capture and store the country information for each bank account.
2. Homepage Redesign: A redesigned homepage will be introduced, accessible through the root URL, which will direct users to the accounts page for easier navigation.
3. Adding more functional tests to HTTP methods in the backend, and adjusting existing unit tests to fit new requirements.
4. Adding branch protection to all the repositories to prevent direct pushes to the main branch.
5. Deploying to multiple development and user-acceptance testing environments before deploying to production.

### Objectives

1. Improved Data Integrity: Incorporating the country field allows the system to manage accounts based on their geographical locations more effectively, enabling precise data segmentation and comprehensive reporting.
2. Enhanced User Experience: The new homepage will provide a more intuitive and user-friendly interface, simplifying the navigation process for users.
3. User Acceptance Testing (UAT): To verify that the new features align with business requirements and operate as intended, the system will undergo deployment in a UAT environment that replicates the production setting. 

## Assumptions and Constraints

### Assumptions

1. Hardware and Software Platform Availability: It is expected that all necessary software platforms—Flask for the backend, Vue.js for the frontend, PostgreSQL for the database, and cloud services like Azure—will remain operational and accessible across different environments throughout the project duration.
2. Technological Stability: The project assumes there will be no major technological disruptions during its timeline. Support for all currently used libraries and services, including Flask and PostgreSQL, will remain stable. Additionally, the software environment versions for the backend, frontend, and database will stay consistent throughout the project lifecycle.
3. Personnel Availability: It is assumed that all required personnel, including developers, testers, business analysts, and system administrators, will be available to participate in the project. Furthermore, all team members are expected to possess the necessary technical skills, such as proficiency in Flask, Vue.js, PostgreSQL, and Azure App Services.
4. Access to Specific Equipment: Teams will have uninterrupted access to any specific hardware needed for the project. Additionally, all essential tools for testing and various environment databases will be accessible and properly configured as required.
5. Data Migration: The project assumes that any necessary data migration, including the handling of historical data prior to the addition of the "country" field, will be executed smoothly without significant issues.

### Constraints

1. Standards Compliance

   - Industry Standards: The solution must adhere to industry standards, including RESTful API design and the use of HTTPS for secure communications.
   - Internal Standards: Compliance with IE Bank’s internal software architecture and database management standards is mandatory.
   - Compatibility Requirements: The web application must be compatible with the following:
      - Operating System: Linux-based servers running Ubuntu 22.04 LTS.
      - Database: PostgreSQL Flexible Server on Azure, configured with 1 vCore, 2 GiB memory, and a maximum of 640 IOPS.
      - Azure Services: Azure App Service Plan - B1.

2. Project Schedule

   - Analysis & Setup (September 1-7, 2024): Finalize requirements, set up environments (local and cloud), establish repositories, and configure CI/CD pipelines.
   - Initial Development (September 8-14, 2024): Develop core backend APIs for CRUD operations and the frontend account management interface. Begin unit testing.
   - Integration & Feature Completion (September 15-21, 2024): Complete all backend and frontend features and conduct integration tests to ensure seamless interaction between components.
   - UAT Deployment & Testing (September 22-28, 2024): Deploy the system to the UAT environment on Azure, perform functional tests, and gather feedback from stakeholders.
   - Bug Fixes & Final Testing (September 29-1, 2024): Address any identified bugs, perform final testing, and optimize system performance.
   - Production Deployment (October 2-7, 2024): Finalize and execute the deployment to the production environment, ensuring system stability and readiness for use.


3. Budget Constraints

   - The project must operate within the allocated budget, ensuring that all expenses related to software, hardware, personnel, and other resources remain within the predefined financial limits.
   - Estimated Costs Monthly:

| Service       | Details       | Monthly Cost
| ------------- | ------------- | -------------
| App Service Plan | Azure App Service(Linux), using a B1(Basic) App Service Plan, estimated number of instances = 2, each instance for B1 has the specifications 1vCPU,1.75 GiB RAM, and 10Gb, cost of ~$55 per month per instance  | ~$110
| ------------- | ----------------------------------------------------------------------------------------------------------------------------- | -----------
| Azure Database  | PostgreSQl for being a flexible server, burstable, Standard_B1ms with specifications of 1 vCore, 2 GiB memory, 640 max iops, estimated number of instance = 2, cost of ~$13 per month per instance  | ~$26
| ------------- | ----------------------------------------------------------------------------------------------------------------------------- | -----------
| Total Monthly Cost  |   | ~$136


4. Preferred Technologies

   - Programming Languages:
      - Backend: Must be developed using Node.js with Express.js as the web framework.
      - Frontend: Must use either React or Vue.js, consistent with existing development standards.
      - Note: Deviations from these technologies are not permitted to maintain consistency with the existing codebase.
   - Development Tools:
      - Version Control: GitHub using the GitHub flow model.
      - CI/CD Pipelines: Azure DevOps.
      - Monitoring: Azure Application Insights.

   - These tools must align with IE Bank’s current development workflow to ensure smooth integration with existing processes and toolchains.

5. Security Requirements

   - Compliance: The system must comply with all relevant security requirements, including the handling of sensitive user information (e.g., account data) in accordance with GDPR and other applicable regulations.
   - Data Encryption: All data must be encrypted both in transit (using HTTPS) and at rest.
   - Authentication and Authorization: Strict enforcement of user authentication and authorization through industry-standard protocols such as OAuth is required.

6. Potential Risks

   - Time Overruns: Delays in development or testing phases may jeopardize meeting UAT or production deployment deadlines.
   - Integration Failures: Challenges in integrating the new "country" field into the existing data model could result in data inconsistencies or database errors.
   - User Resistance: Stakeholders or end-users may reject the new features during UAT, necessitating revisions that could impact the project timeline.

7. Policy and Regulation Compliance 

   - Ensuring that the system adheres to internal policies, data protection laws, and user privacy regulations is critical. The introduction of the "country" field requires compliance with region-specific regulations, especially for international customers, and may impose limitations on data storage and handling practices.



## General System Description

### System Context

The system is divided into three main components: Frontend, Backend, and Database. Each component plays a crucial role in ensuring seamless interaction, data processing, and storage within the application.

Frontend:
* Functionality: The frontend acts as the bridge between the user and the system. Through a web-based interface, users can perform various actions such as creating, updating, and deleting bank accounts.
* Interface: Communication between the frontend and backend is facilitated through HTTP requests, including GET, POST, PUT, and DELETE methods.
* Technology Stack: The frontend is developed using the Vue.js JavaScript framework, ensuring a dynamic and responsive user experience.

Backend:
* Functionality: The backend is responsible for processing requests from the frontend, interacting with the database, and handling operations such as creating, retrieving, updating, and deleting bank accounts. It ensures that all business logic is executed correctly and efficiently.
* Interface: The backend exposes RESTful API endpoints that the frontend interacts with. Communication with the database is managed using SQLAlchemy, enabling robust and secure data operations.
* Technology Stack: Built with Flask (a Python framework), the backend leverages SQLAlchemy for database interactions, ensuring scalability and maintainability.

Database (PostgreSQL):
* Functionality: The PostgreSQL database serves as the central repository for all system data, including account details such as name, balance, currency, status, and country. It manages data storage, retrieval, and integrity.
* Interface: The backend communicates with the database through SQL queries executed via SQLAlchemy, handling operations like inserting, updating, and deleting records efficiently.
* Technology Stack: PostgreSQL, a robust relational database management system, is utilized to ensure reliable and scalable data management.

### Infrastructure Architecture Design

The project’s infrastructure is hosted on Microsoft Azure, maintaining a consistent setup across various environments (development, UAT, production) while allowing for environment-specific configurations.

### Infrastructure Architecture Diagram:

![image](https://github.com/user-attachments/assets/2ae7695e-b5c5-46cf-af39-34f3bc294df3)


### Infrastructure Components:

1. Azure App Service (Frontend):

  - Function: Hosts the frontend application, typically a Vue.js-based single-page application accessible to users via web browsers.
  - Features: Scalable with auto-scaling capabilities to handle varying traffic loads.

2. Azure App Service (Backend):

  - Function: Hosts the Flask-based backend API, managing all incoming API requests from the frontend and performing CRUD operations on the database.
  - Features: Integrated with Azure Application Insights for performance monitoring and error debugging.

3. Azure Database for PostgreSQL:

  - Function: Acts as the database backend, storing all user accounts and related data.
  - Features: Supports vertical scaling for enhanced performance and geo-redundancy for increased availability.

4. Azure Application Insights:

  - Function: Provides comprehensive monitoring for backend services, offering telemetry, logging, and performance metrics to track application health and performance.


### Environments Design

Local Development Environment:

1. Purpose: Facilitates the development and testing of features locally, including the new country attribute, before deploying to the cloud.
2. Components:
   - Local PostgreSQL database (local.db)
   - Flask running in development mode (FLASK_DEBUG=1, ENV=local)
   - Vue.js development server
   - Local environment configuration (NODE_ENV=local)


Cloud Development Environment: 

1. Purpose: Serves as a shared space for development and testing in the cloud.
2. Components:
   - Azure App Service (Frontend & Backend)
   - Azure Database for PostgreSQL
   - Application Insights for monitoring and debugging


User Acceptance Test (UAT) Environment: 

1. Purpose: Mirrors the production environment but is isolated for testing purposes, ensuring that the system functions as expected before deployment.
2. Components:
   - Azure App Service (Frontend & Backend)
   - Separate Azure Database for PostgreSQL (distinct from production)
   - Application Insights for monitoring and testing
   - Configured with stricter policies (e.g., disabled debug mode)


### Release Strategy

The release strategy involves promoting code and infrastructure across different environments in a controlled manner, progressing from development to UAT and finally to production.

Deployment Process:

1. Local Development:

   - Developers develop and test features locally.
   - Once a feature is ready, code is pushed to a version control system (e.g., GitHub).

2. CI/CD Pipeline:

   - Utilize Azure DevOps or GitHub Actions to automatically deploy code changes to the development environment after successful unit and integration tests.

3. User Acceptance Testing (UAT):

   - Upon stabilizing the development environment, changes are promoted to the UAT environment.
   - UAT testers validate that all features function as intended.


4. Production Release:

   - After UAT approval, the final code is promoted to the production environment.
   - Infrastructure as Code (using Bicep) ensures consistent and automated provisioning of resources across all environments.


Infrastructure Deployment:

1. Bicep Files:
   - Define and deploy infrastructure components (App Service, PostgreSQL) for each environment using Bicep, ensuring consistency and automation.

2. Environment-Specific Parameters:
   - Configuration details such as database credentials, API environments (ENV=prod or ENV=dev), and other environment-specific variables are managed through parameter files (e.g., dev.parameters.json, uat.parameters.json, prod.parameters.json).


## Functional requirements

| **Requirement ID** | **Description**                                     | **Engineering Algorithms/Business Rules**                        | **Source of Inputs**                       | **Range of Validity/Validation**                           | **Processing Requirements**                                            | **Outputs Required**                         | **Status**    |
|--------------------|-----------------------------------------------------|------------------------------------------------------------------|--------------------------------------------|------------------------------------------------------------|------------------------------------------------------------------------|----------------------------------------------|---------------|
| **FR-01**          | Allow users to create a new bank account             | Generates unique account number, sets balance to 0.0             | Manual data entry (name, currency, country) | Name must be non-empty; currency must be a valid code (€ or $) | Validate required fields, ensure currency is valid, log action          | New account details in JSON format            | Implemented   |
| **FR-02**          | Allow users to retrieve all existing accounts        | None                                                             | None (GET request)                         | None                                                       | Fetch all accounts from database, handle errors                        | List of accounts in JSON format               | Implemented   |
| **FR-03**          | Retrieve a single account by ID                      | None                                                             | Account ID (URL parameter)                 | Account ID must exist, return 404 if not found            | Fetch account by ID, log errors if not found                           | Account details in JSON format                | Implemented   |
| **FR-04**          | Update existing account details                      | Updates specific fields (name)                                   | Manual data entry (name)                   | Name must be non-empty                                     | Validate inputs, ensure account exists, handle database errors          | Updated account details in JSON               | Implemented   |
| **FR-05**          | Delete an account by ID                              | Deletes the account if it exists                                 | Account ID (URL parameter)                 | Account ID must exist, return 404 if not found            | Verify account existence, handle database errors                        | Deletion confirmation message                 | Implemented   |
| **FR-06**          | Ensure unique account numbers                        | Randomly generates 20-digit account number                        | Automatically generated                   | Must not duplicate existing account numbers               | Check for uniqueness in database, retry if collision occurs             | Unique account number                         | Implemented   |
| **FR-07**          | Display account balance                              | None                                                             | None (GET request)                         | Account ID must exist, balance must be non-negative       | Fetch balance from database, handle errors if account not found          | Account balance in JSON format                | Implemented   |
| **FR-08**          | Provide error messages for missing fields            | Checks for missing required fields                               | Manual data entry (incomplete form)        | Fields must not be empty                                 | Validate required fields, return 400 Bad Request on errors               | Error message in JSON format                  | Implemented   |
| **FR-09**          | Store account creation timestamps automatically      | Captures the time of account creation in the database            | Automatically set on account creation      | The timestamp must reflect the correct creation time      | Save timestamps as UTC format in the `created_at` field                  | Account creation time in JSON                 | Implemented   |
| **FR-10**          | Display list of accounts on the accounts page        | Fetch all accounts and display in table format                   | GET request to API (`/accounts`)           | All accounts must be fetched from backend API             | Display accounts in a table format with details                          | Display accounts in a table format            | Implemented   |
| **FR-11**          | Ensure account balance starts at 0.0                 | Automatically sets balance to 0.0 during account creation        | Automatically generated (on account creation) | Balance must be zero initially                          | Set balance to 0.0 during creation                                       | Account balance initialized to 0.0             | Implemented   |
| **FR-12**          | Format account details for consistent API responses   | Structures the account data (ID, name, account number, balance, etc.) for API responses | Account data from the database             | All fields must be correctly populated before sending the response | Ensure all account fields (ID, name, balance, currency, etc.) are formatted before response | JSON response with structured account data      | Implemented   |
| **FR-13**          | Return 404 for non-existent account deletions         | Ensures account exists before deletion                           | Account ID (URL parameter)                 | Account must exist, return 404 if not found               | Check existence, handle errors, rollback on failure                      | 404 error message                             | Implemented   |
| **FR-14**          | Support account creation through POST API             | Validates input, saves new account to database                   | JSON payload (name, currency, country)     | Name and country must be non-empty; currency must be valid | Validate fields, log action, store in database                           | Created account details in JSON               | Implemented   |
| **FR-15**          | Display homepage when users access the root URL       | Load homepage with welcome message                               | URL Access (`"/"`)                         | None                                                       | Serve the homepage component from frontend                                 | Display welcome message and navigation to accounts page | Implemented   |
| **FR-16**          | Return appropriate HTTP status codes                 | Sends appropriate status codes (200, 400, 404) based on success or failure | API requests (POST, GET, PUT, DELETE)      | Must return correct status codes based on operation outcome | Validate operation success, return status codes accordingly              | HTTP status codes (200, 404, etc.)           | Implemented   |
| **FR-17**          | Display confirmation on account deletion             | Sends confirmation message to frontend after account is deleted | Account deletion                           | None                                                       | Verify deletion success, log action                                       | Confirmation message                          | Implemented   |
| **FR-18**          | Automatically set account status to "Active" when created | Sets the account status to "Active" by default when a new account is created | Automatically set during account creation   | Status must always be set to "Active" upon account creation | Ensure the status is initialized to "Active" during creation              | Status field set to "Active"                  | Implemented   |
| **FR-19**          | Log database connection info in /skull route         | Returns the current database connection information              | None (GET request to `/skull`)             | Database info must be valid and accessible               | Return connection details like host, port, username                       | Display database connection info              | Implemented   |
| **FR-20**          | Allow users to navigate to accounts page from homepage | Provide a navigation button from homepage                        | Button click on homepage                   | Button click must be valid and linked to accounts page   | Redirect to accounts page upon button click                               | Navigate to accounts page                     | Implemented   |


## Non-Functional Requirements

1. Security

| **Security Requirement ID** | **Description**                                                                 | **Status**    | **Environment**                  |
|-----------------------------|---------------------------------------------------------------------------------|---------------|----------------------------------|
| **SEC-01**                  | Ensure that all communication between the frontend and backend is using TLS (HTTPS). | Implemented   | Development, UAT                 |
| **SEC-02**                  | Ensure that database credentials and secrets are stored securely using GitHub secrets. | Implemented   | Development, UAT                 |
| **SEC-03**                  | Logs should be stored securely and include access logs for tracking failed/successful login attempts. | In Progress   | Development, UAT, Production     |
| **SEC-04**                  | Database connections should be secured, and only the backend server should have access to the database. | Implemented   | UAT                              |
| **SEC-05**                  | Sensitive environment variables should not be hardcoded and should be managed securely. | Implemented   | Development, UAT                 |


2. Availability and Reliability

| **Requirement ID** | **Description**                                                              | **Status**      | **Environment**  |
|--------------------|------------------------------------------------------------------------------|-----------------|------------------|
| **AR-01**          | The system must maintain 99.9% availability during working hours             | In Progress     | Production       |
| **AR-02**          | The system should support automatic backup server in case of a failure      | In Progress     | Production       |
| **AR-03**          | Schedule maintenance windows for updates outside business hours             | Planned         | Production       |
| **AR-04**          | Ensure the backend services (Flask API) auto-restart on failure             | Implemented     | Development, UAT |
| **AR-05**          | The system should handle at least 1000 users                                | In Progress     | Production       |


3. Recoverability

| **Requirement ID** | **Description**                                                                 | **Status**    | **Environment**           |
|--------------------|---------------------------------------------------------------------------------|---------------|---------------------------|
| **RC-01**          | The system should support automatic database backups                           | In Progress   | Development, UAT, Production |
| **RC-02**          | The system should be able to restore the latest database backup within 15 minutes of a disaster. | In Progress   | UAT, Production            |
| **RC-03**          | Application recovery should occur within 10 minutes of failure.               | In Progress   | Development, UAT, Production |
| **RC-04**          | Database backup integrity must be verified automatically                      | In Progress   | UAT, Production            |
| **RC-05**          | The system should go back to the last stable state within 30 minutes in case of critical failures. | Planned       | UAT, Production            |


4. Business Continuity

| **Requirement ID** | **Description**                                                                         | **Status** | **Environment**          |
|--------------------|-----------------------------------------------------------------------------------------|------------|--------------------------|
| **BC-01**          | The system must support business continuity by switching to a failover environment.    | Planned    | Production               |
| **BC-02**          | The system must ensure zero data loss for critical transactions in case of system failure. | Planned    | UAT, Production           |
| **BC-03**          | Ensure critical business processes continue without disruption during a disaster.      | Planned    | Production               |
| **BC-04**          | Test with real-time failover scenarios to ensure the system performs as expected.      | Planned    | UAT, Production           |
| **BC-05**          | Maintain communication with users during a disaster to keep them informed about service status. | Planned    | UAT, Production           |



5. Cost Management

| **Requirement ID** | **Description**                                                                       | **Status**    | **Environment**       |
|--------------------|---------------------------------------------------------------------------------------|---------------|-----------------------|
| **CM-01**          | Optimize database size                                                                 | Implemented   | UAT                   |
| **CM-02**          | Limit the number of environments running concurrently                                 | Implemented   | UAT, Development      |
| **CM-03**          | Track and review cloud expenses monthly to ensure costs are under control.            | Implemented   | UAT, Development      |
| **CM-04**          | Implement budgets and alerts for monthly cloud expenses.                             | In Progress   | UAT, Production       |
| **CM-05**          | Use free-tier resources where applicable.                                            | Implemented   | Development           |



6. System Maintenance and Support

| **Requirement ID** | **Description**                                                                                     | **Status**    | **Environment**          |
|--------------------|-----------------------------------------------------------------------------------------------------|---------------|--------------------------|
| **MS-01**          | Application logs must be continuously monitored for errors and anomalies.                         | Implemented   | UAT                      |
| **MS-02**          | The system must have alerts configured for downtime or critical failures.                          | In Progress   | UAT, Production           |
| **MS-03**          | Users can report issues directly through a support page linked to the system.                      | Planned       | UAT, Production           |
| **MS-04**          | Ensure all development environments are synced with production configurations for testing purposes. | In Progress   | Development, UAT          |
| **MS-05**          | Regular backups should be scheduled to ensure minimal data loss in case of a system failure.        | Implemented   | UAT                      |


## Software modelling

### Entity Relationship(ER) Diagram

### Local_db

| **Key**         | **Value**   |
|-----------------|-------------|
| id              | INT(PK)     |
| name            | VARCHAR(32) |
| account_number  | VARCHAR(20) |
| balance         | FLOAT       |
| currency        | VARCHAR(1)  |
| country         | VARCHAR(32) |
| status          | VARCHAR(10) |
| created_at      | DATETIME    |
               

### Data flow diagram

1. External Entities
   - User:
      - Role: Interacts directly with the API to perform various account-related actions.
      - Actions: Creating new accounts, managing existing accounts, updating account information, and deleting accounts as necessary.

2. Processes/Account Management

   - Create Account (POST /accounts):

      - Function: Facilitates the creation of a new bank account.
      - Attributes: Includes essential details such as name, currency, and country.

   - Retrieve All Accounts (GET /accounts):

      - Function: Fetches a comprehensive list of all bank accounts stored in the database.
      - Usage: Enables users to view all existing accounts in the system.

   - Retrieve a Specific Account (GET /accounts/{id}):

      - Function: Retrieves detailed information for a specific account based on its unique identifier (ID).
      - Usage: Allows users to access individual account details as needed.

   - Update Account (PUT /accounts/{id}):

      - Function: Updates the information of an existing account.
      - Attributes: Allows modification of account details such as name, currency, and other relevant fields.

   - Delete Account (DELETE /accounts/{id}):

      - Function: Removes a specific account from the system.
      - Outcome: Ensures that deleted accounts are no longer accessible or retrievable.

3. Data Stores/PostgreSQL Database

   - Purpose: Serves as the primary repository for all account-related information.
   - Stored Data: Includes comprehensive details for each account, such as name, balance, currency, country, and status.
   - Functionality: Manages data storage, retrieval, updates, and deletions to ensure data integrity and availability.

```mermaid
flowchart TD
    user[User] -->|Create Account, Delete Account, Edit Account| process[Account Management System]
    process -->|Success/Failure| user
    process --> db[(Database)]
    
    subgraph Create Account Process
        process -->|Enter Account Name & Currency| db
        process -->|Select Account & New Value| db
        process -->|Select Account| db
        db -->|Account Edited| process
        db -->|Account Created| process
        db -->|Account Deleted| process
    end

```

### Use Case and Sequential Model

1. Create Account

| **Attribute**          | **Description**                                                                                                                                                                     |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Use Case**           | Create Account                                                                                                                                                                      |
| **Summary**            | A user can create a new bank account (name, currency, country)                                                                                                                    |
| **Basic Flow**         | 1. The user accesses the "Create Account" form on the frontend.<br>2. The system requests the name, currency, and country details.<br>3. The user provides the required details.<br>4. The frontend sends the information to the backend API (POST /accounts).<br>5. The backend validates the data and creates the account in the database.<br>6. The backend responds with the newly created account details.<br>7. The frontend displays a confirmation message and updates the accounts list with the new account. |
| **Alternative Flows**  | In step 5, if the required fields (name) are missing, the backend returns a 400 Bad Request error.                                                                                   |
| **Preconditions**      | The user must have access to the account creation.                                                                                                                                 |
| **Postconditions**     | The account is created in the system, and the user can now view it in the accounts list.                                                                                             |


```mermaid
flowchart TD
    A[Open Webpage] --> B[Go to Accounts Page]
    B --> C[Click on Create Account button]
    C --> D[Enter Account Name]
    D --> E[Enter Account Currency]
    E --> F[Enter Account Country]
    F --> G[Click Submit Button]
    G --> H[Account Created ✔️]
```

2. Delete Account

| **Attribute**          | **Description**                                                                                                                                                                     |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Use Case**           | Delete Account                                                                                                                                                                      |
| **Summary**            | A user can delete a bank account, removing it from the database.                                                                                                                    |
| **Basic Flow**         | 1. The user selects an account to delete from the accounts list.<br>2. The frontend sends a request to the backend API (DELETE /accounts/{id}).<br>3. The backend verifies the account ID and deletes the account from the database.<br>4. The backend responds with a success message.<br>5. The frontend displays and removes the account from the list. |
| **Alternative Flows**  | None.                                                                                                                                                                                |
| **Preconditions**      | The user must have access to delete the account.                                                                                                                                     |
| **Postconditions**     | The account is removed from the system.                                                                                                                                              |


```mermaid
flowchart TD
    A[Open Webpage] --> B[Go to Accounts Page]
    B --> C[Click on the Delete Button Next to Desired Account]
    C --> D[Account Deleted ❌]
```


3. Update Account

| **Attribute**          | **Description**                                                                                                                                                                     |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Use Case**           | Update Account                                                                                                                                                                      |
| **Summary**            | A user can update an existing bank account by modifying the account’s name and/or country.                                                                                         |
| **Basic Flow**         | 1. The user selects an existing account from the list.<br>2. The system displays the current account name and country for editing.<br>3. The user modifies the account's name and/or country.<br>4. The frontend sends the updated information to the backend API (PUT /accounts/{id}).<br>5. The backend validates the data and updates the account in the database.<br>6. The backend responds with the updated account details.<br>7. The frontend displays a confirmation message and updates the accounts list with the modified account. |
| **Alternative Flows**  | In step 5, if the required fields (name) are missing, the backend returns a 400 Bad Request error.                                                                                   |
| **Preconditions**      | The user must have access to modify the account.                                                                                                                                     |
| **Postconditions**     | The account details are updated in the system.                                                                                                                                      |


```mermaid
flowchart TD
    A[Open Webpage] --> B[Go to Accounts Page]
    B --> C[Click on the Edit Button Next to Desired Account]
    C --> D[Enter New Value]
    D --> E[Click Update Button]
    E --> F[Account Edited ✔️]
```

## Software Quality Assurance (SQA) requirements

### Test Plan

The Test Plan outlines the strategies and methodologies to ensure the Bank Account Management System meets all functional, security, and performance requirements. The goal is to validate that both backend and frontend components operate seamlessly and follow the specified standards.

### Testing Approach

The comprehensive testing strategy for the Bank Account Management System encompasses multiple levels of testing to ensure robustness, security, and optimal performance. The approach includes:

1. Unit Testing

   - Objective: Validate individual components of the backend, such as database models and API routes, to ensure they function correctly in isolation.
   - Scope: Focus on testing specific functions, methods, and classes within the backend codebase.

2. Functional Testing

   - Objective: Ensure that backend APIs perform as expected when handling various inputs and scenarios.
   - Scope: Test API endpoints for correct responses, data handling, and business logic execution.

3. Integration Testing

   - Objective: Verify seamless interaction between the frontend and backend, ensuring that data flows correctly and interfaces communicate without issues.
   - Scope: Test the end-to-end workflows, including data retrieval, submission, and updates across the system.

4. User Acceptance Testing (UAT)

   - Objective: Mimic the production environment to validate that the system meets all business requirements and stakeholder expectations.
   - Scope: Conduct testing sessions with end-users to ensure functionality aligns with real-world use cases and requirements.

### Testing Approach

1. Pytest: Utilized for backend unit testing to ensure individual components function correctly.
2. Postman: Employed for testing API endpoints, verifying responses, and simulating frontend interactions.
3. GitHub Actions (CI/CD): Facilitates continuous testing and integration, automating the deployment pipeline.
4. Azure Application Insights: Monitors system performance, tracks error logs, and provides telemetry data for ongoing performance assessments.

### Tests to be Performed

1. Backend Tests (Flask API)

   - Unit Tests

      - Model Validation:
         - Ensure the Account model is created correctly with attributes such as name, balance, currency, country, and status.
         - Verify that default values (e.g., balance = 0.0, status = Active) are appropriately assigned.
      - Route Testing:
         - POST /accounts: Confirm that accounts can be created successfully with valid data, including the new country field.
         - GET /accounts: Validate that all accounts are accurately retrieved from the database.
         - PUT /accounts/: Ensure that updates to account details (e.g., name, currency) are processed correctly.
         - DELETE /accounts/: Verify that accounts are deleted properly and that attempting to retrieve a deleted account returns a 404 error.


   - Error Handling Tests

      - Future Implementation: Test scenarios involving missing fields, invalid data types, and incorrect HTTP methods to ensure the system handles errors gracefully.


2. Frontend Tests (Vue.js)

   - Functional Tests

      - Create Account:
         - Ensure the account creation form accurately captures name, currency, and country fields.
         - Verify that newly created accounts are displayed correctly in the user interface.
      - View Accounts:
         - Confirm that all accounts are listed properly within the frontend table.
         - Update Account:
         - Test the “Edit Account” modal to ensure it updates account details as intended.
      - Delete Account:
         - Verify that deleting an account removes it from the UI and that the user receives a success notification.

   - Validation Tests

      - Ensure that required fields (name, currency, country) are validated before form submission.
      - Test frontend error messages for scenarios involving invalid or missing data inputs.


3. Integration Tests

   - Frontend and Backend Interaction:
      - Frontend Simulation: Use Postman to simulate frontend interactions by sending GET, POST, PUT, and DELETE requests to Flask API endpoints.
      - Backend and Database Interaction: Confirm that the backend processes these requests correctly, interacts with the PostgreSQL database (e.g., creating or retrieving accounts), and returns expected responses.


4. User Acceptance Testing (UAT)

   - Environment: Conduct UAT in an environment that closely mirrors production to ensure realistic testing conditions.
   - Key Validations:
      - Account Creation: Verify the inclusion and functionality of the new country field.
      - CRUD Operations: Ensure all Create, Read, Update, and Delete operations perform as expected.
      - Error Handling and Security: Confirm that the system meets business requirements regarding error handling and adheres to security protocols.

5. Current Coverage Insights

![image](https://github.com/user-attachments/assets/3c9e5075-6492-44f0-8859-b61ebab51626)



