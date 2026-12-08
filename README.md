# Campus Notice Board

## Project Overview

Campus Notice Board is a lightweight REST API designed to provide campus club announcements and event information to students through a centralized platform.

The application allows students to retrieve campus notices, including club activities, upcoming events and important announcements.

## Target Users

- College and university students
- Campus clubs
- Student communities

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | Runtime environment |
| JavaScript | Programming language |
| Node.js HTTP Module | API server |
| Node.js Test Runner | Automated testing |
| npm | Package management |
| Git and GitHub | Version control |

## Prerequisites

Before running the project, ensure that the following tools are installed:

- Node.js 18 or later
- npm
- Git

## Getting Started

### 1. Clone the repository

```bash
git clone -b chore/repo-cleanup https://github.com/mukesh-2096/repo-rescue-mukesh-2096.git
cd repo-rescue-mukesh-2096
```

### 2. Install dependencies

```bash
npm install
```

### 3. Environment Configuration

Refer to `.env.example` for environment configuration.

| Variable | Description | Default |
|---|---|---|
| PORT | Port on which the HTTP server runs | 3000 |

The application uses port 3000 by default. No additional configuration is required to run the application.

To use a custom port on Windows CMD:

```cmd
set PORT=4000
npm start
```

On Linux or macOS:

```bash
PORT=4000 npm start
```

Keep sensitive environment values in your local `.env` file and never commit them to Git.

## Running the Application

Start the server using:

```bash
npm start
```

The application will be available at:

http://localhost:3000

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Returns the application health status |
| GET | `/notices` | Returns the list of campus notices |

### Health Check

Open http://localhost:3000/health

Example response:

```json
{
  "status": "ok"
}
```

### Campus Notices

Open http://localhost:3000/notices

Example response:

```json
[
  {
    "id": 1,
    "club": "Coding Club",
    "text": "Hack night on Friday, 6 PM"
  },
  {
    "id": 2,
    "club": "Music Club",
    "text": "Open mic auditions next week"
  }
]
```

## Running Tests

Execute the automated tests using:

```bash
npm test
```

The existing automated test verifies that the application contains at least one campus notice.

## Architecture Overview

The application follows a simple client-server architecture using the built-in Node.js HTTP module.

```text
Client / Browser
       |
       v
Node.js HTTP Server
       |
       v
Request Handler
       |
       +---- /health
       |
       +---- /notices
       |
       v
JSON Response
```

Campus notices are currently stored in an in-memory JavaScript array. The application does not require an external database or third-party dependencies.

## Project Structure

```text
repo-rescue-mukesh-2096/
├── .github/
│   └── pull_request_template.md
├── docs/
│   ├── PRD.md
│   └── PROBLEM_STATEMENT.md
├── src/
│   └── server.js
├── tests/
│   └── notices.test.js
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Project Documentation

- [Problem Statement](docs/PROBLEM_STATEMENT.md)
- [Product Requirements Document (PRD)](docs/PRD.md)

## Contribution Guidelines

- Create an issue before starting a change.
- Work on a separate branch instead of committing directly to `main`.
- Use meaningful commit messages following the `<type>: <what changed>` format.
- Review staged changes before committing.
- Run automated tests before opening a pull request.
- Include a clear pull request description and linked issue.
- Never commit sensitive credentials or unnecessary generated files.

## License

The package metadata declares the MIT License.