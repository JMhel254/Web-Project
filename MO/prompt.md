# Project Prompts: Philippine Outsourcing Website (PHP MVC)

> **Instructions:** Use these prompts sequentially to build the project. Provide the AI with the relevant context (like previously generated code) for best results.

---

### Phase 1: Foundation & Architecture

**Prompt 1: Database Schema**
"Based on the following table definitions, generate the complete SQL `CREATE TABLE` statements for a MySQL database. Use the `InnoDB` engine and ensure all specified primary keys, foreign keys, and constraints are included.

*   **`users`**: `id` (PK), `username` (UNIQUE), `email` (UNIQUE), `password_hash`, `role` (ENUM 'admin', 'super_admin'), `created_at`.
*   **`services`**: `id` (PK), `title`, `slug` (UNIQUE), `description`, `image_url`, `is_published`, `created_at`.
*   **`jobs`**: `id` (PK), `title`, `slug` (UNIQUE), `description`, `location`, `status` (ENUM 'active', 'expired', 'filled'), `expiry_date`, `created_at`.
*   **`updates`**: `id` (PK), `title`, `slug` (UNIQUE), `content`, `image_url`, `category_id` (FK to `categories`), `author_id` (FK to `users`), `is_published`, `created_at`.
*   **`categories`**: `id` (PK), `name` (UNIQUE), `slug` (UNIQUE).
*   **`contact_submissions`**: `id` (PK), `name`, `email`, `subject`, `message`, `submitted_at`."

**Prompt 2: Folder & File Structure**
"Generate a `bash` script that creates the following directory structure and empty placeholder files for a custom PHP MVC framework."

/outsourcing-website/
├── app/
│   ├── controllers/      # Handles user requests and business logic
│   │   ├── AuthController.php          # Handles login, registration, logout
│   │   ├── ContactController.php       # Handles the contact form page and submission
│   │   ├── HomeController.php          # Handles the homepage
│   │   ├── JobsController.php          # Handles the public job listings page
│   │   ├── ServicesController.php      # Handles the public services page
│   │   ├── UpdatesController.php       # Handles the public updates/blog page
│   │   └── admin/                      # Controllers for the admin panel (protected)
│   │       ├── AdminController.php     # Base controller for admin area (checks login/role)
│   │       ├── CategoryController.php  # CRUD for Update Categories
│   │       ├── DashboardController.php # Admin panel homepage
│   │       ├── JobController.php       # CRUD for Jobs
│   │       ├── ServiceController.php   # CRUD for Services
│   │       ├── SubmissionController.php# Views contact form submissions
│   │       ├── UpdateController.php    # CRUD for Updates
│   │       └── UserController.php      # CRUD for Users (Super Admin only)
│   │
│   ├── models/           # Interacts with the database
│   │   ├── Category.php
│   │   ├── ContactSubmission.php
│   │   ├── Job.php
│   │   ├── Service.php
│   │   ├── Update.php
│   │   └── User.php
│   │
│   ├── views/            # HTML templates (the "V" in MVC)
│   │   ├── layouts/
│   │   │   ├── main.php              # Main public template (header, footer)
│   │   │   └── admin.php             # Admin panel template (sidebar, header)
│   │   ├── pages/                    # Views for the main public pages
│   │   │   ├── home.php
│   │   │   ├── about.php
│   │   │   ├── contact.php
│   │   │   ├── jobs.php              # List of all jobs
│   │   │   ├── job-single.php        # View for a single job post
│   │   │   ├── services.php          # List of all services
│   │   │   ├── service-single.php    # View for a single service
│   │   │   ├── updates.php           # List of all updates (blog)
│   │   │   └── update-single.php     # View for a single update
│   │   ├── auth/                     # Views for authentication
│   │   │   ├── login.php
│   │   │   └── register.php
│   │   ├── admin/                    # Views for the admin panel
│   │   │   ├── dashboard.php
│   │   │   ├── categories/
│   │   │   │   ├── index.php         # List categories
│   │   │   │   ├── create.php        # Form to add new
│   │   │   │   └── edit.php          # Form to edit
│   │   │   ├── jobs/
│   │   │   │   ├── index.php, create.php, edit.php
│   │   │   ├── services/
│   │   │   │   ├── index.php, create.php, edit.php
│   │   │   ├── submissions/
│   │   │   │   ├── index.php         # List all submissions
│   │   │   │   └── view.php          # View a single submission
│   │   │   ├── updates/
│   │   │   │   ├── index.php, create.php, edit.php
│   │   │   └── users/
│   │   │       ├── index.php, create.php, edit.php
│   │   └── errors/                   # Views for error pages
│   │       └── 404.php
│   │
│   └── core/             # The brain of your framework
│       ├── App.php                 # Main application class / autoloader
│       ├── Controller.php          # Base controller class (all controllers extend this)
│       ├── Database.php            # Handles DB connection (PDO)
│       ├── Model.php               # Base model class (all models extend this)
│       ├── Router.php              # Maps URLs to controllers/methods
│       └── helpers.php             # Common functions (e.g., redirect(), session checks)
│
├── public/               # The ONLY folder accessible from the web (Web Root)
│   ├── css/
│   │   ├── style.css               # Main stylesheet
│   │   └── admin.css               # Styles for the admin panel
│   ├── js/
│   │   ├── main.js                 # Main JavaScript file
│   │   └── admin.js                # JS for the admin panel
│   ├── images/                     # Static images like logos, icons
│   ├── uploads/                    # User-uploaded content
│   │   ├── services/               # Images for services
│   │   └── updates/                # Images for updates/blog posts
│   ├── .htaccess                   # Rewrites all requests to index.php for SEO
│   └── index.php                   # Single entry point for the entire application
│
└── config/
    └── config.php                # DB credentials, site name, base URL, etc.


**Prompt 3: URL Rewriting (`.htaccess`)**
"Create the content for a `.htaccess` file to be placed in the `/public/` directory. It must achieve two things:
1.  Prevent direct access to files outside of the `/public/` directory.
2.  Rewrite all incoming requests (except for existing files like CSS or images) to a single entry point: `index.php`, passing the URL path as a `GET` parameter named `url`."

**Prompt 4: Configuration File**
"Generate the code for `config/config.php`. This file should define constants for the database connection (DB_HOST, DB_USER, DB_PASS, DB_NAME) and the base URL of the application (APP_URL)."

**Prompt 5: Core Database Class**
"Write the PHP code for a `core/Database.php` class. It must use the **PDO** extension. It should be a singleton class to ensure only one database connection is made. Include methods for preparing statements, binding values, executing, and fetching results (both single and multiple rows)."

**Prompt 6: Core Router Class**
"Write the PHP code for a `core/Router.php` class. Its primary job is to parse the `url` parameter from the `$_GET` array, map it to a specific **Controller** class and **method**, and then instantiate and call them. It should handle default routes (e.g., for the homepage) and a 404 error if the controller or method is not found."

**Prompt 7: Base Controller & Model**
"Create the code for two abstract base classes:
1.  `core/Controller.php`: Should have a method `view()` that loads a view file and passes data to it.
2.  `core/Model.php`: Should instantiate the `Database` class in its constructor so that all child models have access to the database connection."

**Prompt 8: Main Entry Point (`index.php`)**
"Write the code for `public/index.php`. This script should be the single entry point for the entire application. It needs to:
1.  Start a user session.
2.  Load the configuration file and all the core classes (Router, Controller, etc.).
3.  Instantiate the Router and dispatch the request."

---

### Phase 2: Backend Development

**Prompt 9: User Model & Authentication Logic**
"Create the `app/models/User.php` model. It must extend the base `Model`. Include the following public methods:
*   `register($data)`: Hashes the password using `password_hash()` and inserts a new user.
*   `login($email, $password)`: Finds a user by email and verifies the password using `password_verify()`. Returns user data on success, `false` on failure.
*   `findByEmail($email)`: Finds a user by their email address."

**Prompt 10: Authentication Controller**
"Create the `app/controllers/AuthController.php`. It must have methods for:
*   `login()`: Shows the login form view.
*   `register()`: Shows the registration form view.
*   `processLogin()`: Handles the POST request from the login form, uses the `User` model, and on success, sets `$_SESSION` variables and redirects to the admin dashboard.
*   `processRegister()`: Handles the POST request from the registration form.
*   `logout()`: Destroys the session and redirects to the homepage."

**Prompt 11: Base Admin Controller (Security)**
"Create a base `app/controllers/admin/AdminController.php` that extends the core `Controller`. Its `__construct()` method must check if a user is logged into the session and if their role is 'admin' or 'super_admin'. If not, it must immediately redirect to the login page."

**Prompt 12: Admin CRUD Template (for Services)**
"Generate the full PHP code for managing 'Services' in the admin panel. All admin controllers must extend `AdminController`.
1.  **Model (`app/models/Service.php`):** Create a model with full CRUD methods: `getAll()`, `getById($id)`, `create($data)`, `update($id, $data)`, and `delete($id)`.
2.  **Controller (`app/controllers/admin/ServiceController.php`):** Create a controller with methods corresponding to the model: `index()` (lists all services), `create()` (shows form), `store()` (handles form submission), `edit($id)` (shows form with data), `update($id)`, and `destroy($id)`.
3.  **Views:** Create basic placeholder view files for `index`, `create`, and `edit` in the `app/views/admin/services/` directory."

> **Note:** You can reuse **Prompt 12** as a template for creating the CRUD functionality for **Jobs**, **Updates**, and **Categories** by simply changing the names.

---

### Phase 3: Frontend Development

**Prompt 13: Main Layout View**
"Create the code for the main public layout file: `app/views/layouts/main.php`. It should include:
*   A complete HTML5 boilerplate.
*   Placeholders in the `<head>` for a dynamic `<title>` and `<meta name="description">`.
*   A header section with navigation links (Home, About, Services, etc.).
*   A main content area where the specific page view will be rendered.
*   A footer section."

**Prompt 14: Public Page Controller & View (for Services)**
"Generate the code to display the public 'Services' page.
1.  **Controller (`app/controllers/PageController.php`):** Add a method `services()`. This method should use the `Service` model to fetch all published services. It should then load a view and pass the services data, a title, and a description to it.
2.  **View (`app/views/pages/services.php`):** Create the view file. It should loop through the `$data['services']` array passed from the controller and display each service's title, image, and description in a card format."

> **Note:** You can reuse **Prompt 14** as a template for creating the public-facing **Jobs**, **Updates**, and **About** pages.

---

### Phase 4: SEO & Final Polish

**Prompt 15: `robots.txt` File**
"Generate the content for a `robots.txt` file to be placed in the `/public/` directory. It should disallow all web crawlers from indexing the `/admin/` section of the site and suggest the location of the sitemap."

**Prompt 16: Dynamic Sitemap Generator**
"Create a standalone PHP script named `sitemap_generator.php` that can be run to generate a `sitemap.xml` file. This script should:
1.  Connect to the database.
2.  Fetch all public-facing, SEO-friendly URLs from the `services`, `jobs`, and `updates` tables (using their slugs).
3.  Construct a valid XML sitemap output, including `<loc>`, `<lastmod>`, and `<changefreq>` tags for each URL."