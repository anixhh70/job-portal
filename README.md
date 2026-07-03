"# Job Portal Web Application (Flask + SQLite)

## Overview

A beginner-friendly Job Portal built with Flask and SQLite. Users can
register, log in, browse jobs, and apply for them. An admin can add jobs
and view applications.

## Features

-   User Registration & Login
-   Session-based Authentication
-   Logout
-   Admin Panel to Add Jobs
-   Dynamic Job Listings
-   Apply for Jobs
-   Applications Tracking using SQL JOIN
-   SQLite Database

## Tech Stack

-   Python
-   Flask
-   SQLite
-   HTML
-   CSS
-   Jinja2

## Important Routes

  Page           URL
  -------------- -----------------
  Home           `/`
  Register       `/register`
  Login          `/login`
  Jobs           `/jobs`
  Admin Panel    `/admin`
  Applications   `/applications`
  Logout         `/logout`

## How to Run

1.  Install Flask:

``` bash
pip install flask
```

2.  Run:

``` bash
python app.py
```

3.  Open http://127.0.0.1:5000/

## Admin Usage

1.  Visit `/admin`
2.  Add Title, Company, Location and Salary.
3.  Save the job.
4.  Visit `/jobs` to see the job.

## User Usage

1.  Register.
2.  Login.
3.  Open `/jobs`.
4.  Click **Apply**.
5.  Visit `/applications` to view submitted applications (admin view).

## Database

-   users
-   jobs
-   applications

## Learning

-   Flask Routing
-   CRUD
-   SQLite
-   SQL JOIN
-   Sessions
-   Jinja2

## Author

**Anish Vishwakarma**
