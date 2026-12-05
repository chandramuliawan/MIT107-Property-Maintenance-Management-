# 🏠 MendMate — Property Management Tracker

> **MendMate** - Your Property Maintenance Hub.

A simple maintenance management platform that helps tenants report property issues and gives property agents a clear way to review, prioritise and resolve them.

The goal is to keep maintenance requests organised, make their progress easy to follow, and preserve a clear record of completed work.

---
## 🌐 Access the Live Prototype

You can access the MendMate prototype directly through the deployed [GitHub Pages] website without downloading or installing the project.

**Live Prototype:** https://chandramuliawan.github.io/MIT107-Property-Maintenance-Management-/

The frontend is hosted using **GitHub Pages**, while **Supabase** provides authentication, database services and access control.

> **Note:** The online prototype is a demonstration of the current application. Some functionality may depend on the availability and configuration of the connected Supabase project.

**Public Testing Notice**

MendMate is currently available as a public demonstration prototype. The application connects to a shared Supabase testing database, which may be modified, reset or cleared during development without prior notice.

Please use test accounts and dummy information only. Do not submit real personal information, confidential tenant details or sensitive property information.

## 🔑 Demo Login Credentials

The following seeded accounts are provided for assignment assessment and demonstration purposes.

| User Role | Email | Password |
|---|---|---|
| Tenant | chandra@gmail.com | c12345 |
| Tenant | manasa@gmail.com | m12345 |
| Property Agent | jeff@agent.com | j12345 |

**Notes:**
- These accounts are connected to the shared Supabase testing environment.
- Each account provides access according to its assigned user role.
- Please do not change account credentials or account permissions during assessment.
- These credentials are intended for testing the demonstration prototype only.

---

## 💻 Run the Frontend Locally

The project can also be downloaded and run locally for development, testing or further exploration.

### Requirements

- Node.js installed on your machine.
- A Supabase project configured with the required database structure and security policies.

### Setup Instructions

**1. Clone or download the repository**

Clone the project using Git:

```bash
git clone https://github.com/chandramuliawan/MIT107-Property-Maintenance-Management-.git
```

Alternatively, download the repository directly from GitHub.

**2. Configure Supabase**

    **Using the existing prototype:** The repository is configured to connect to the shared Supabase testing environment. No separate Supabase project is required to explore the existing application.

    **Setting up an independent version:** If you intend to run your own instance, configure a separate Supabase project and follow the steps below to set up the database and update the frontend credentials.


Open `frontend/supabase-config.js` and configure the following values using your own Supabase project credentials:

- `SUPABASE_URL` – Your Supabase project URL.
- `SUPABASE_ANON_KEY` – Your project's publishable/anon key.

Never expose a Supabase `service_role` key or other secret keys in frontend code.

**3. Set up the database**

Apply the SQL setup script located at:

`Backend_tools/property_maintenance_supabase_setup.sql`

Ensure that the `public` schema is exposed through the Supabase Data API and that the required Row Level Security (RLS) policies are enabled.

**4. Start the local server**

From the repository root, run:

```bash
node server.js
```

Alternatively, use:

```bash
npm start
```

The included Node.js server uses built-in modules, so no additional dependency installation is required.

**5. Open the application**

Once the server is running, visit:

`http://localhost:3000`

### User Accounts & Access

- **Tenant accounts:** Can be created through the application's sign-in page.
- **Agent accounts:** Must be created and assigned the `AGENT` role by an administrator, following the instructions in the SQL setup script.

Supabase has email-confirmation settings that may require newly registered tenants to verify their email address before signing in. This email-confirmation is currently disabled in the shared prototype environment to simplify registration and testing. Developers configuring their own Supabase project may enable this feature through their authentication settings.

---

## 🔧 Application Architecture & Security

The frontend is located in `frontend/` and uses **Supabase Auth** for user authentication and the **Supabase JavaScript client** to communicate with the backend services.

Database access is governed by **Supabase Row Level Security (RLS)** policies, which restrict access to maintenance records according to user permissions and roles.

The project uses the following services:

| Component | Technology / Service | Purpose |
|---|---|---|
| Frontend hosting | GitHub Pages | Hosts the deployed web application. |
| Frontend development | HTML, CSS and JavaScript | Provides the user interface and application functionality. |
| Backend services | Supabase | Provides authentication and database services. |
| Authentication | Supabase Auth | Handles user sign-in and account authentication. |
| Database | Supabase PostgreSQL | Stores user accounts and maintenance records. |
| Database security | Supabase Row Level Security (RLS) | Enforces data-access restrictions according to configured policies. |
| Local development | Node.js | Runs the frontend locally through the included development server. |

The Supabase publishable/anon key is used by the frontend to initialise the Supabase client. This key is not a substitute for database security; access restrictions must be enforced through correctly configured authentication and RLS policies. Secret keys, including the `service_role` key, must never be exposed in browser-side code.

Prototype Security & Testing Considerations

MendMate is currently deployed as a public prototype for assignment demonstration, testing and developer exploration. Some security and authentication configurations have been simplified to make the application easier to access and evaluate.

**Public Supabase Configuration**

The application uses a Supabase publishable/anon key in its frontend configuration. Since GitHub Pages hosts static files, this key must be accessible to the browser and can therefore be viewed by anyone inspecting the deployed application or its source code.

This is an expected characteristic of the current architecture. The publishable key is not an administrative credential, and database access must remain protected through authentication, RLS policies and appropriate database permissions.

**Simplified Authentication**

Email confirmation is currently disabled, and MFA is not required for the prototype. Tenant self-registration is enabled to allow users to create test accounts without additional verification steps.

These settings are intended for demonstration convenience and should be reviewed before any production deployment.

**Direct API Access**

Because the frontend communicates directly with Supabase, users can also interact with the database API through external tools such as Postman. Requests are not restricted to those originating from the MendMate interface.

Access to database records and operations is governed by the configured authentication, Row Level Security (RLS) policies and database permissions. These controls apply regardless of whether requests originate from the MendMate interface or an external API client. The current architecture does not include a dedicated application backend that centralises all request validation and business logic.

**Production Considerations**

Before the application is used in a real-world environment, further security measures should be considered, including:

- Enforcing email verification and appropriate authentication requirements.

- Introducing MFA where appropriate.

- Reviewing and strengthening RLS policies and database permissions.

- Adding server-side validation for sensitive operations.

- Introducing additional controls for account registration and API abuse.

- Reviewing data protection, privacy and operational requirements.

The current configuration is intended for a limited testing environment and should not be treated as a production-ready security implementation.

The Supabase publishable key is used by the frontend to initialise the Supabase client. Secret keys, including the service_role key, must never be exposed in browser-side code.

---

### API Documentation & Testing

The Postman collection is included in:

`Backend_tools/Property Maintenance Management.postman_collection.json`

It documents the available backend API requests and can be used to inspect and test the application's backend functionality.

The collection uses the following environment variables:

- `{{base_url}}` – Supabase project URL.
- `{{api_key}}` – Supabase publishable/anon key.

These values must be configured for the relevant Supabase project before running the requests.

### Application Routes

| Route | Purpose |
|---|---|
| `/login` | User sign-in |
| `/tenant/dashboard` | Tenant maintenance dashboard |
| `/tenant/issues/new` | Submit a new maintenance request |
| `/agent/dashboard` | Agent maintenance dashboard |
| `/issues/:id` | View or manage an individual maintenance issue |

The application provides separate tenant and agent experiences through role-based access control. Supabase authentication and database security policies determine which maintenance records each user can access.

---

## ✨ Features

### For tenants
- Sign in to a personal account.
- Submit a maintenance request with a title, category and description.
- View submitted requests and track their status.
- See the priority assigned by the property agent.
- Review resolved requests and their resolution dates.

### For property agents
- View maintenance requests assigned to them.
- Review tenant, property and issue details.
- Assign a priority to new requests.
- Move issues into maintenance.
- Mark completed work as resolved.
- View resolved requests as read-only history.

---

## 🔄 How It Works

Every maintenance request follows the same three-stage workflow:

`OPEN` → `IN_PROGRESS` → `RESOLVED`

| Status | Meaning | Available action |
|---|---|---|
| **OPEN** | A tenant has submitted a new request. It is waiting for agent review. | Assign a priority and start maintenance. |
| **IN_PROGRESS** | The agent has reviewed the request and maintenance is underway. | Mark as resolved. |
| **RESOLVED** | The maintenance request has been completed. | View the record or return to the dashboard. |

A new issue is automatically created with the `OPEN` status. Its priority remains unassigned until an agent reviews it.

When an agent marks an issue as resolved, the system records the resolution date and updates the `lastUpdated` timestamp. Resolved issues are retained as read-only records.

---

## 🧱 Application Structure

The prototype is intentionally kept small so that its core functionality can be built and tested within the planned development timeframe.

### Core screens

The application uses a maximum of **three core screen templates**:

1. **Login** – Shared sign-in screen for tenants and agents.
2. **Dashboard** – Shows maintenance requests relevant to the signed-in user.
3. **Issue Details** – Used to submit, view and manage maintenance requests.

The dashboard and issue-details screens adapt to the user's role and the issue's current status. These are variations of the same core screens, not additional screen templates.

### Data model

The design uses a maximum of **three database entities**. The current model has two:

| Entity | Purpose |
|---|---|
| `User` | Stores account details and the user's role. |
| `Issue` | Stores maintenance request details, status, priority and relevant dates. |

Tenants and agents are represented as roles within the `User` model, rather than separate database entities.

### Issue information

A maintenance record includes:
- Issue ID and title
- Tenant and property address
- Issue category and description
- Date reported
- Current status and assigned priority
- Last updated date
- Date resolved, once completed

---

## 🔐 Security & Responsible Use

The application handles account details, tenant information and property addresses. That information should only be accessible to people who need it to use the system.

Our approach is to:
- Restrict tenants to viewing their own maintenance requests.
- Restrict agents to requests assigned to them.
- Protect account credentials and use appropriate authentication.
- Validate information submitted through the application.
- Use safe database access methods to reduce the risk of injection attacks.
- Review and test AI-assisted code before it is incorporated into the project.

Security is part of the development process, not something added at the end. The implementation should be reviewed and tested before the application is used with real user information.

### Privacy & Ethics

We aim to handle personal information with care and use it only for the purposes of managing maintenance requests.

Our approach is guided by the **[ACM Code of Ethics and Professional Conduct](https://www.acm.org/code-of-ethics)**, particularly its principles on avoiding harm, being honest and trustworthy, respecting privacy, protecting confidentiality, and building secure systems.

In practice, this means:
- **Purposeful data use:** Collect and use only the information needed to operate the maintenance service. Tenant details and property information are not to be exploited or used for unrelated purposes.
- **Privacy and confidentiality:** Keep personal information private and prevent access or disclosure without authorisation.
- **Appropriate access:** Make information available according to each user's role and responsibilities.
- **Honest communication:** Represent the application's capabilities and limitations accurately.
- **Responsible development:** Consider how design and implementation decisions could affect tenants and agents, and address foreseeable risks.

We do not intend to sell, exploit or use users' personal information for unrelated purposes. The team is responsible for making sure the implemented application reflects these commitments.

---

## 🧪 Testing & AI Code Review

This section records the testing carried out before the prototype is presented or released. Complete the dates, outcomes and notes as testing progresses. Only mark a test as passed once it has actually been performed and its result has been checked.

### Application Testing Log

| Test area | What will be checked | Test date | Result | Notes / fixes |
|---|---|---|---|---|
| Login & authentication | Valid and invalid login attempts; correct dashboard displayed for each role. | 26/11/2026 | [PASS] | Three seeded users can log in properly, bounced back when it is not correct credentials. Register also works. Tenant and agent are directed to correct dashboard accordingly |
| Tenant issue submission | Required fields, successful issue creation, automatic `OPEN` status and date logged. | 27/11/2026 | [PASS] | Validation worked correctly, issues were successfully created, OPEN status and date logged automatically. |
| Tenant access control | Tenant can view their own requests but cannot access another tenant's requests. | 27/11/2026 | [PASS] | Tenant could only access and view their own maintenance requests. No unauthorised access to other tenant requests was observed.|
| Agent access control | Agent can view and manage only the requests assigned to them. | 01/12/2026 | [PASS] | Agents only see the issues assigned to them. Note: Agents can take issues from different tenants at different addresses. |
| Priority & status workflow | Agent can assign priority and move an issue through `OPEN` → `IN_PROGRESS` → `RESOLVED` in the intended order. | 29/11/2026 | [PASS] | Agents can move issues through the intended workflow once a priority has been assigned.|
| Resolution history | `dateResolved` and `lastUpdated` are recorded correctly; resolved issues are read-only. | 26/11/2026 | [PASS] | Fix issue #13, now dates on dateResolved and dateUpdated are working correctly |
| Input validation & security | Missing or invalid input is handled; role restrictions work; database input is handled safely. | 30/11/2026 | [PASS] | Required fields and invalid inputs were tested. Role-based restrictions were also checked. A basic SQL injection-style login attempt was unsuccessful. Further security testing of direct API requests and database operations remains necessary.  |
| Usability & compatibility | Navigation, readability and layout on the browsers and devices selected for testing. | 26/11/2026 | [PASS] | Check all button and links, all are working properly. Missing field is also handled. |

### AI-Generated Code Review Log

AI-assisted code must be manually reviewed by a team member before it is merged or included in the prototype. The reviewer should understand what the code does and check its correctness, security and suitability for the project.

| Code / component reviewed | Reviewer | Manual review date | Issues found / changes made | Review outcome |
|---|---|---|---|---|
| Front-End component | Chandra | 01/12/2026 | Minor pathing to be more consistent accross files. Refactoring codes | [Approved] |
| Supabase RLS | Chandra | 26/11/2026 | None changed. | [Approved] |
| Backend Tools, including Postman API test file | Chandra | 02/12/2026 | Postman collection is not an AI generated code, rather than log of the test result using postman. Checked to review test being done. Result as per noticed that revealing public key for the public test purposes allow some post request to go through. | [Approved, with note] |


### OWASP TOP 10

The following assessment uses the OWASP Top 10:2025 as its reference framework, prioritising vulnerabilities relevant to the application's architecture and functionality. The application uses:
Frontend: HTML, CSS and JavaScript
Authentication: Supabase Authentication
Database: Supabase PostgreSQL
Hosting: GitHub Pages

Not all OWASP categories are equally applicable to this prototype. Testing therefore focuses on relevant security risks categories rather than attempting to assess every category exhaustively.

| OWASP Category | Review date | Review notes/outcome |
|---|---|---|
| A01 – Broken Access Control | 26/11/2026 | Verify that users can only access and perform actions permitted by their assigned roles. We have two tenants and one agents. Each tenant cannot see the other's issue and tenant can't access agent's dashboard. |
| A02 – Security Misconfiguration | 25/11/2026 | RLS policies have been configured for the relevant database tables to restrict access according to user permissions. The Supabase project dashboard is accessible only to the three developers. However, the Supabase API remains publicly reachable using the frontend publishable key, with access governed by authentication, database permissions and RLS policies. |
| A05 – Injection | 26/11/2026 | The login page is tested agaisnt common injection of "' OR '1'='1" and it successfully blocked the log in. |
| A06 – Insecure Design | 25/11/2026 | Similar to A01, the design of the application is modular such that tenant's and agent's flow in different transition. Some of the design, for example date resolution logic, is automated by system where the date are not user based, but system based such that no date tampering possible hence the data integrity is kept.  |
| A07 – Authentication Failures | 25/11/2026 | Using the three users, we erify that authentication and session management behave as expected. Invalid credentials blocking, log out, and the apps remember past data. |
| A08 – Software or Data Integrity Failures | 26/11/2026 | Role-based access restrictions were tested through the application interface. Direct API access remains possible, so database permissions and RLS policies are important to protecting application data independently of the frontend. |
| A10 – Mishandling of Exceptional Conditions | 26/11/2026 | The application, through help of Supabase default design, handles invalid inputs, unexpected states and failed operations; and able to log and send out error message to the front end as well. |

[**] **Note** : Aside of the direct API access due to supabase key being public for the public test prototype. Full disclaimer on **//Application Structure & Security//** part of readme.

### Testing Summary

- **Testing period:** 25/11/2026 - 02/12/2026
- **Final test date:** 02/12/2026
- **Outstanding issues:** None, pending v2 of the prototype design.
- **Release:** v1 - Public Testing Prototype at https://tinyurl.com/hk24tz67
- **Reviewed by:** Chandra Muliawan, Jefferson Pardo, and Manasa Vidya

---

## 🚧 Project Status

**Status:** Functional Prototype – Public Testing

The initial scope covers user login, role-based dashboards, maintenance issue submission, agent review, status updates and resolved-issue history.

The prototype is limited to three core screens and no more than three database entities. Features such as mobile applications, contractor access, contractor scheduling, real-time notifications, online payments and advanced analytics are outside the current scope.

The current version provides the essential maintenance-request workflow, including user authentication, role-based dashboards, issue submission, agent review, priority assignment, status updates and resolved-issue history.

---

### Prototype Availability

MendMate is developed as an academic prototype for demonstration and assessment purposes. The live application and its connected Supabase testing environment are intended to remain available during the assessment period.

Following the completion of assessment, the development team may discontinue the hosting service or deactivate the shared database environment. As a result, the live prototype, seeded accounts and associated test data may no longer be accessible.

---

## 🚀 Future Development

The current prototype focuses on the essential maintenance-request workflow: **Tenant reports → Agent reviews → Agent manages → Issue resolved.** The ideas below are potential next steps for developing the prototype into a more complete property maintenance management platform. They are future opportunities, not features included in the current build.

### 1. Mobile Application & Media Support

Develop a dedicated mobile application to make maintenance reporting and follow-up more convenient. Tenants could take or upload photos and short videos of an issue directly from their phones, while agents could review evidence and manage requests while on the move. Push notifications could keep tenants and agents informed when a request is accepted, assigned, updated or resolved.

**Further planning:** [Define target platforms, user workflows, supported media types, notification events and privacy requirements.]

### 2. Third-Party Maintenance Contractor Portal

Introduce a dedicated portal for external maintenance contractors. Contractors could see relevant available jobs based on their trade and designated service areas. For example, a plumbing contractor servicing Brunswick could view plumbing requests in that area after a property agent has reviewed and accepted them. Contractors could then accept or decline jobs, coordinate visits and submit completion notes or photos.

Access would need to be limited to jobs that match each contractor's trade, service area and permissions; contractors should not automatically have access to every maintenance request in their suburb.

**Further planning:** [Define contractor profiles, trade categories, service areas, job visibility rules, acceptance process and completion reporting.]

### 3. Maintenance Scheduling & Workflow Automation

Expand the maintenance workflow to support appointment coordination between property agents, tenants and contractors. The system could track proposed and confirmed visit times, contractor progress and completion updates. Notifications could be triggered by important events, reducing manual follow-up and keeping everyone involved informed.

**Further planning:** [Define appointment workflows, who can schedule or change visits, status updates, notification channels and how scheduling connects with the contractor portal.]

### Longer-term direction

Together, these enhancements could evolve the prototype from a basic issue-tracking tool into a connected maintenance platform:

**Tenant → Property Agent → Maintenance Contractor → Completed Maintenance**

These enhancements are outside the current prototype scope. Each would need to be assessed separately for development effort, data-model changes, privacy, security and access control. In particular, a mobile app and contractor portal would introduce additional user workflows and testing requirements beyond the current three-screen and three-entity constraints.

---

## 📝 Development Notes

AI tools may be used to support implementation and debugging. Any AI-generated code must be reviewed by the team, tested and understood before it is merged into the project. The team remains responsible for the code that is delivered.

---

## 👤 About the Creator

**CHANDRA MULIAWAN - DHE26010008** (dhe26010008@danfordhe.vic.edu.au)

served as the Project Manager and Lead Tester for this prototype, overseeing project coordination, development progress, and software testing. Interested in developing practical solutions that simplify property maintenance workflows and improve communication between tenants, property agents, and maintenance teams.

**MANASA VIDYA - DHE26010056** (dhe26010056@danfordhe.vic.edu.au)

Served as the Co-Founder and Frontend Developer for MendMate, responsible for frontend design, user interface development, navigation, validation, and tenant-side testing. Passionate about creating intuitive digital solutions that improve usability, accessibility, and user experience.

**JEFFERSON PARDO - DHE26010135** (dhe26010135@danfordhe.vic.edu.au)

Technical Leader and Backend Developer with approximately three years of experience in software development. Passionate about adopting new technologies to enhance user experience and deliver more comprehensive and effective software solutions.

---

## 📐 UML Diagrams

The diagrams below describe the planned structure and behaviour of the current prototype.

### Class Diagram

Shows the main classes, their attributes, relationships and issue-related enumerations.

![Property Management Tracker – Class Diagram - 1](images/property_management_class_diagram_p1.png)

![Property Management Tracker – Class Diagram - 2](images/property_management_class_diagram_p2.png)


### Sequence Diagrams

Illustrate the main interactions between users, the portal, the backend and the database.

#### 1. Log a Maintenance Issue

![Property Management Tracker – Sequence Diagram - 1](images/property_management_sequence_diagrams_p1.png)

#### 2. View Ticket Status

![Property Management Tracker – Sequence Diagram - 2](images/property_management_sequence_diagrams_p2.png)

#### 3. Review and Update an Issue

![Property Management Tracker – Sequence Diagram - 3](images/property_management_sequence_diagrams_p3.png)

---
