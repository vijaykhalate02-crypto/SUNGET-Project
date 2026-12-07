
# ☀️ SunGET – Solar Business & Customer Enquiry Management System

A responsive, database-integrated solar business website with customer enquiry management, secure staff authentication, and PostgreSQL-based data storage powered by Supabase.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 📌 Project Overview

**SunGET** is a modern solar business web application designed to establish a professional digital presence, showcase solar energy products, capture potential customer enquiries, and provide authorized staff with a centralized enquiry dashboard.

The application integrates a responsive frontend with Supabase backend services and a PostgreSQL relational database.

This project demonstrates practical implementation of web development, database management, API integration, asynchronous JavaScript, authentication, authorization, and database-level security.

---

## 🎯 Problem Statement

Businesses that rely on manual customer enquiry collection may face challenges such as:

- Unorganized customer information.
- Inefficient enquiry collection processes.
- Difficulty accessing customer records.
- Inconsistent or invalid customer data.
- Unauthorized access to sensitive information.
- Lack of a centralized enquiry management platform.

SunGET addresses these challenges by providing a digital platform for collecting, storing, and securely accessing customer enquiries.

---

## 💡 Proposed Solution

The application provides an integrated solution consisting of:

- A responsive customer-facing business website.
- A digital product showcase.
- A validated customer enquiry form.
- A cloud-based relational database.
- A secure staff authentication system.
- A centralized enquiry viewing dashboard.
- Database-level access control.

---

## 🚀 Key Features

### 1. Responsive Business Website

- Modern and user-friendly interface.
- Responsive layout for desktop, tablet, and mobile devices.
- Interactive navigation menu.
- Solar product showcase.
- Customer-focused enquiry section.
- Accessible navigation controls.

### 2. Customer Enquiry Management

- Digital customer enquiry submission.
- Automatic storage of enquiries in PostgreSQL.
- Customer name, email, phone number, product interest, and message collection.
- Automatic enquiry timestamp generation.
- Submission confirmation messages.
- Error handling for unsuccessful submissions.
- Prevention of repeated clicks during submission.

### 3. Staff Authentication

- Email and password-based authentication.
- Supabase Authentication integration.
- Staff authorization through a dedicated database table.
- Session restoration after page refresh.
- Secure sign-out functionality.
- Restricted access to customer records.

### 4. Staff Dashboard

- Centralized customer enquiry viewing.
- Dynamic data retrieval from PostgreSQL.
- Displays up to 100 recent enquiries.
- Latest enquiries displayed first.
- Automatic display of customer contact information.
- Loading, empty-state, and error messages.
- Dynamic table rendering using JavaScript.

### 5. Data Validation & Security

- HTML and JavaScript-based input validation.
- Indian mobile number format validation.
- Database-level email validation.
- Mandatory field constraints.
- Primary and foreign key relationships.
- Product category restrictions.
- Row Level Security (RLS).
- Staff-based data access authorization.
- Honeypot-based basic bot protection.
- Safe rendering of customer-provided text.

---

## 🛠️ Technology Stack

| Technology | Implementation |
|------------|----------------|
| HTML5 | Semantic website structure |
| CSS3 | Responsive layouts and styling |
| JavaScript | Application logic and DOM manipulation |
| Supabase | Backend-as-a-Service |
| PostgreSQL | Relational database management |
| SQL | Database schema, constraints and security policies |
| Supabase Authentication | User authentication and session management |
| Supabase JavaScript SDK | Frontend and backend communication |
| Git | Version control |
| GitHub | Source code management |
| GitHub Pages | Supported deployment platform |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Customer] --> B[SunGET Website]
    B --> C[Product Showcase]
    B --> D[Enquiry Form]
    D --> E[Input Validation]
    E --> F[Supabase API]
    F --> G[(PostgreSQL Database)]

    H[Staff Member] --> I[Staff Login]
    I --> J[Supabase Authentication]
    J --> K[Staff Authorization]
    K --> L[Row Level Security]
    G --> L
    L --> M[Staff Dashboard]
```

The application follows a frontend-to-cloud architecture, where the browser communicates with Supabase services and database access is controlled through PostgreSQL security policies.

---

## 🗄️ Database Design

The application uses two primary relational database tables.

### Enquiries Table

Stores customer information and product-related enquiries.

| Column | Data Type | Description |
|--------|-----------|-------------|
| id | BIGINT | Unique enquiry identifier |
| name | TEXT | Customer name |
| email | TEXT | Customer email address |
| phone | TEXT | Customer mobile number |
| interest | TEXT | Selected product category |
| message | TEXT | Customer requirements |
| created_at | TIMESTAMPTZ | Enquiry submission timestamp |

### Staff Table

Stores references to authorized staff accounts.

| Column | Data Type | Description |
|--------|-----------|-------------|
| user_id | UUID | Primary key and authentication user reference |
| created_at | TIMESTAMPTZ | Staff registration timestamp |

### Entity Relationship Diagram

```mermaid
erDiagram
    AUTH_USERS ||--o| STAFF : "authorizes"

    AUTH_USERS {
        UUID id PK
    }

    STAFF {
        UUID user_id PK, FK
        TIMESTAMPTZ created_at
    }

    ENQUIRIES {
        BIGINT id PK
        TEXT name
        TEXT email
        TEXT phone
        TEXT interest
        TEXT message
        TIMESTAMPTZ created_at
    }
```

Staff access to enquiries is controlled through Row Level Security policies rather than a direct foreign key relationship.

---

## 🔄 Application Workflow

### Customer Workflow

1. Customer visits the SunGET website.
2. Customer explores available solar products.
3. Customer selects a product of interest.
4. Customer fills out the enquiry form.
5. Application validates the submitted information.
6. Valid data is submitted through the Supabase API.
7. PostgreSQL stores the enquiry.
8. Customer receives a submission confirmation.

### Staff Workflow

1. Staff member opens the staff access section.
2. Staff member enters login credentials.
3. Supabase authenticates the user.
4. Database policies verify staff authorization.
5. Authorized customer records are retrieved.
6. Recent enquiries are displayed in the dashboard.
7. Staff member can securely sign out.

---

## 🔐 Security Implementation

Security is implemented at both the application and database levels.

### Access Control

| Operation | Public User | Unapproved Account | Approved Staff |
|-----------|-------------|--------------------|----------------|
| View website | Yes | Yes | Yes |
| Submit enquiry | Yes | Yes | Yes |
| Read customer records | No | No | Yes |
| Update customer records | No | No | No |
| Delete customer records | No | No | No |

### Security Measures

- Supabase email and password authentication.
- PostgreSQL Row Level Security policies.
- Staff authorization using authenticated user IDs.
- Restricted database permissions.
- Database-level CHECK constraints.
- Client-side form validation.
- Honeypot-based spam prevention.
- Safe DOM rendering using `textContent`.
- Public API key configuration without exposing service-role credentials.

Public users can submit enquiries, but only approved staff members can retrieve customer records.

---

## ⚙️ Data Validation Rules

| Field | Validation |
|-------|------------|
| Name | Between 2 and 80 characters |
| Email | Valid email format, maximum 120 characters |
| Phone | Valid 10-digit Indian mobile number |
| Product Interest | Predefined product categories |
| Message | Between 10 and 1000 characters |
| Created At | Automatically generated timestamp |

### Supported Product Categories

- Solar Panels
- DC Meter
- AC Meter
- Ammeter
- Other

These validation rules help maintain consistency and integrity of customer information.

---

## 📂 Project Structure

```text
SunGET-Website/
│
├── index.html
├── style.css
├── script.js
├── supabase.js
├── supabase-setup.sql
├── test-connection.html
├── .gitignore
└── README.md
```

| File | Description |
|------|-------------|
| index.html | Main website and application interface |
| style.css | Responsive design and styling |
| script.js | Form handling, authentication and dashboard logic |
| supabase.js | Supabase client configuration |
| supabase-setup.sql | Database schema and security policies |
| test-connection.html | Database connectivity testing |
| .gitignore | Git exclusion configuration |
| README.md | Project documentation |

---

## 💻 Installation & Setup

### Prerequisites

- Modern web browser
- Git
- Supabase account
- Python, Node.js, or VS Code Live Server

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/SunGET-Website.git
```

```bash
cd SunGET-Website
```

### Step 2: Create a Supabase Project

1. Visit https://supabase.com.
2. Create a new Supabase project.
3. Navigate to the SQL Editor.
4. Open the `supabase-setup.sql` file.
5. Execute the complete SQL script.

This creates the required database tables, validation constraints, permissions, and Row Level Security policies.

### Step 3: Configure Supabase

Open the `supabase.js` file and replace the placeholder credentials.

```javascript
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";

const SUPABASE_ANON_KEY = "YOUR_SUPABASE_PUBLIC_KEY";
```

**Important:** Never expose a service-role key or secret API key in frontend code.

### Step 4: Run the Application

Using Python:

```bash
python -m http.server 5500
```

Alternatively, using Node.js:

```bash
npx serve .
```

Or use the Live Server extension in Visual Studio Code.

For the Python server, open:

```text
http://localhost:5500
```

### Step 5: Test Database Connectivity

Open:

```text
http://localhost:5500/test-connection.html
```

Verify the connection test results before using the application.

---

## 👥 Staff Account Configuration

1. Open the Supabase Dashboard.
2. Navigate to Authentication.
3. Select Users.
4. Create a user with an email and password.
5. Confirm the user account.
6. Open the SQL Editor.
7. Execute the following query with the registered staff email.

```sql
INSERT INTO public.staff (user_id)
SELECT id
FROM auth.users
WHERE email = 'staff@example.com';
```

The approved staff member can now sign in and retrieve customer enquiries.

---

## 🌐 Deployment

The frontend can be deployed using GitHub Pages.

1. Upload the project to a GitHub repository.
2. Open repository Settings.
3. Navigate to Pages.
4. Select Deploy from a branch.
5. Select the `main` branch.
6. Select the root directory.
7. Save the configuration.

Ensure that Supabase is correctly configured before deployment.

Remove the connection testing page before public deployment if it is no longer required.

---

## 📸 Project Screenshots

<!-- Add actual project screenshots to this section. -->

### Homepage

<!-- ![Homepage](screenshots/homepage.png) -->

### Product Showcase

<!-- ![Products](screenshots/products.png) -->

### Customer Enquiry Form

<!-- ![Enquiry Form](screenshots/enquiry-form.png) -->

### Staff Login

<!-- ![Staff Login](screenshots/staff-login.png) -->

### Staff Dashboard

<!-- ![Dashboard](screenshots/dashboard.png) -->

---

## 📈 Business Impact

The application is designed to deliver the following business benefits:

- Digitized customer enquiry collection.
- Centralized customer information management.
- Reduced dependency on manual record keeping.
- Improved consistency of customer data.
- Controlled access to sensitive information.
- Easier identification of potential customer leads.
- A foundation for future CRM and business reporting solutions.

---

## 🧠 Technical Skills Demonstrated

### Frontend Development

- Semantic HTML5
- Responsive CSS design
- JavaScript DOM manipulation
- Event handling
- Form validation
- Dynamic table rendering

### Backend Integration

- Backend-as-a-Service architecture
- Supabase JavaScript SDK
- API integration
- Asynchronous programming
- Async/Await
- Error handling

### Database Management

- PostgreSQL
- SQL queries
- Relational database design
- Primary and foreign keys
- CHECK constraints
- Data integrity
- Database permissions

### Application Security

- User authentication
- Session management
- Staff-based authorization
- Row Level Security
- Input validation
- Basic spam prevention

### Software Development

- Modular code organization
- Git version control
- Technical documentation
- Application configuration
- Database connectivity testing

---

## 🔮 Future Enhancements

- Advanced admin dashboard.
- Customer enquiry search and filtering.
- Lead status and conversion tracking.
- Pagination for large datasets.
- CSV and Excel export functionality.
- Automated email notifications.
- Product demand analytics.
- Interactive business reporting.
- Customer Relationship Management integration.
- CAPTCHA and server-side rate limiting.
- Additional automated application testing.

---

## ⚠️ Current Project Status

The frontend, enquiry submission logic, staff authentication flow, database schema, and security policies are implemented in the source code.

A configured Supabase project is required to test and operate the complete application.

Advanced production-level spam protection, lead tracking, analytics, and record management are planned enhancements.

---

## 👨‍💻 About the Developer

### Vijay Khalate

Passionate about building modern, user-friendly, and database-integrated web applications that address real-world business challenges.

This project demonstrates practical knowledge of frontend development, backend integration, relational database management, authentication, and application security.

### Connect With Me

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YOUR-USERNAME)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](YOUR-LINKEDIN-PROFILE-URL)

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL-ADDRESS)

---

## 🤝 Feedback & Contributions

Feedback, suggestions, and improvements are welcome.

Feel free to explore the repository, raise an issue, or suggest new features.

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a star.

---

<p align="center">
  <b>Designed & Developed by Vijay Khalate</b>
</p>

<p align="center">
  Building Digital Solutions for Real-World Business Challenges
</p>
