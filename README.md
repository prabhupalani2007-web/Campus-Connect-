# CampusConnect
CampusConnect is a college event management application built with React, Vite, Flask, and MySQL.

Needs Node.js 18+, Python 3.10+, and MySQL. The database setup script is in `database/campusconnect.sql`. Import it only into a **new/empty** database: it creates the database and includes DROP TABLE statements for the project tables.

## Setup (PowerShell)
1. Import `database/campusconnect.sql` into MySQL (only on a fresh project database).
2. In `CampusConnect\backend`, create a local `.env` file with your MySQL connection details (never commit this file):

       DB_HOST=127.0.0.1
       DB_PORT=3306
       DB_USER=root
       DB_PASSWORD=your_mysql_password
       DB_NAME=campusconnect
       SECRET_KEY=generate_a_long_random_secret

3. In CampusConnect\backend:

    py -m venv .venv
    .venv\Scripts\python -m pip install -r requirements.txt
    .venv\Scripts\python set_password.py

   Run `set_password.py` separately for each account (user IDs 1, 2 and 3) to set its password.
    .venv\Scripts\python app.py

4. In a second window, in CampusConnect\frontend:

    npm install
    npm run dev

Open http://localhost:5173.

`set_password.py` shows each account's login email and replaces only its password_hash with a salted hash.

## Using it
Student Centre, Organizer Studio and Administration each ask for that role's login.
One account is signed in per browser; logging in at another building switches accounts.
This setup is for local use. Hosting it online needs HTTPS, secure cookies and a production server.

## Tests
`backend/test_api.py` changes passwords and writes rows. It only runs when DB_NAME ends in `_test`.
