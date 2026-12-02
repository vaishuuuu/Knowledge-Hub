# Knowledge Hub

A full-stack knowledge-management app where signed-in users write, search, tag and share articles.

**Stack:** Node.js, Express, MySQL, JWT authentication, bcrypt, vanilla JavaScript (ES6+), HTML5, CSS3

## Features
- Register and log in (passwords hashed with bcrypt, sessions via JWT)
- Create, read, update and delete articles; only the author can edit or delete
- Search by title or body, filter by tag
- Parameterised SQL queries and safe DOM rendering (protects against SQL injection and XSS)

## Run locally
1. Install Node.js 18+ and MySQL 8+
2. `git clone <your-repo-url> && cd knowledge-hub`
3. `npm install`
4. `mysql -u root -p < schema.sql`
5. `cp .env.example .env` and fill in your MySQL password and a long random `JWT_SECRET`
6. `npm start`, then open http://localhost:3000

## REST API
| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Create account |
| POST | /api/auth/login | Log in, returns JWT |
| GET | /api/articles?q=&tag= | List or search articles |
| GET | /api/articles/:id | Read one article |
| POST | /api/articles | Create article |
| PUT | /api/articles/:id | Update (author only) |
| DELETE | /api/articles/:id | Delete (author only) |

## Ideas to extend
Pagination, article comments, role-based access, unit tests with Jest and Supertest, Docker setup.
