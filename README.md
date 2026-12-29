# 💼 JobPortal

A simple job board web application built with PHP, MySQL, HTML, CSS and JavaScript as an academic project.

## Screenshot

![JobPortal home page](screenshot.jpg)

## Features

- User registration, login and logout (passwords are hashed)
- Job listings stored in MySQL, visible to logged-in users
- Search by job title or company, with job type and location filters
- Job details page with company website and email application links
- User dashboard
- Contact form with input validation
- Home, Companies and About pages
- Responsive layout for mobile screens

## Tech Stack

| Layer    | Technology            |
|----------|-----------------------|
| Frontend | HTML, CSS, JavaScript |
| Backend  | PHP (PDO)             |
| Database | MySQL                 |

## Getting Started

### Requirements

- [XAMPP](https://www.apachefriends.org/) (or any server with PHP and MySQL)

### Installation

1. Clone the repository into the `htdocs` folder of XAMPP:

   ```bash
   git clone https://github.com/IsithaUmayanga/academic-project-website.git
   ```

2. Start **Apache** and **MySQL** from the XAMPP Control Panel.

3. Open `http://localhost/phpmyadmin` and import `database.sql`. This creates the `job_portal` database with sample data.

4. Check the database settings in `config.php`:

   ```php
   $host = 'localhost';
   $dbname = 'job_portal';
   $username = 'root';
   $password = '';
   ```

5. Visit `http://localhost/academic-project-website/`

### Demo Login

| Email              | Password   |
|--------------------|------------|
| `john@example.com` | `password` |

These credentials are for local testing only.

## Project Structure

```
academic-project-website/
├── index.php          # Home page
├── jobs.php           # Job listings with search and filters
├── job-details.php    # Single job view
├── companies.php      # Featured companies
├── about.php          # About and team
├── contact.php        # Contact form
├── register.php       # User registration
├── login.php          # User login
├── logout.php         # End session
├── dashboard.php      # User dashboard
├── config.php         # Database connection and helper functions
├── database.sql       # Database schema and sample data
├── pexels.jpg         # Background image
├── screenshot.jpg     # Home page screenshot
└── README.md
```

## Current Limitations

- Jobs can only be added or removed directly in the database
- Contact form messages are not saved or emailed
- Company list and dashboard statistics are static
- Pagination buttons are placeholders

## Future Improvements

- Employer panel to add, edit and delete jobs
- Online job applications with CV upload
- Saved jobs and application history
- Escape all user data on output and add CSRF protection

## Team

- Jnith Chathurva
- Theekshana Samadhi
- Isitha Umayanaga
- Sithumini A
