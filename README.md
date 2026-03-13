# GitHub Access Report Service

A Spring Boot backend service that connects to GitHub and generates a report showing which users have access to which repositories within a given organization. The service authenticates with GitHub using a Personal Access Token, retrieves repository and collaborator data via the GitHub REST API, aggregates this information into a user-centric view, and exposes a REST API endpoint that returns a structured access report in JSON format.

## Features

* **Secure GitHub Authentication**
  Authenticates with GitHub using a Personal Access Token (PAT) provided via an environment variable.

* **Paginated API Calls**
  Automatically handles GitHub API pagination using the `Link` header, enabling support for organizations with many repositories.

* **Concurrent Data Fetching**
  Uses a bounded thread pool (`ExecutorService`) to fetch collaborators for repositories in parallel for improved performance.

* **User-Centric Aggregation**
  Aggregates repository access information by user, showing which repositories each user can access.

* **REST API Endpoint**
  Exposes a simple HTTP endpoint to generate and retrieve the access report in JSON format.

---

## Technology Stack

* Java
* Spring Boot
* Gradle
* GitHub REST API
* Jackson (JSON Processing)

---

## Prerequisites

Before running the project, ensure the following are installed:

* Java 17 or later
* Gradle (or use the included Gradle Wrapper)
* GitHub Personal Access Token with appropriate permissions

---

## GitHub Token Setup

This service requires a GitHub Personal Access Token.

1. Go to GitHub → Settings → Developer Settings → Personal Access Tokens
2. Generate a **Classic Token**
3. Enable permissions:

* `repo`
* `read:org`

Then set the environment variable.

### Windows (PowerShell)

```
$env:GITHUB_TOKEN="your_github_token_here"
```

### Linux / macOS

```
export GITHUB_TOKEN=your_github_token_here
```

---

## Project Setup

Clone the repository:

```
git clone <your-repository-url>
cd github_access_report_backend
```

Build the project:

```
./gradlew build
```

Run the application:

```
./gradlew bootRun
```

The server will start on:

```
http://localhost:3001
```

---

## API Endpoint

Generate the access report for a GitHub organization:

```
GET /api/v1/access-report?org=<organization_name>
```

Example request:

```
http://localhost:3001/api/v1/access-report?org=Akshat-m-java
```

---

## Example Response

```
{
  "organization": "Akshat-m-java",
  "generated_at": "2026-03-13T18:00:52Z",
  "total_repositories": 4,
  "total_users": 1,
  "users": [
    {
      "username": "theakshatmishra",
      "repository_count": 4,
      "repositories": [
        {
          "private": false,
          "repository": "Akshat-m-java/test1",
          "permission": "admin"
        }
      ]
    }
  ]
}
```

---

## How It Works

1. The application authenticates with GitHub using the provided Personal Access Token.
2. It fetches all repositories for the given organization.
3. For each repository, the service retrieves collaborator information.
4. The data is aggregated to map **users → repositories they can access**.
5. The aggregated result is returned through a REST API endpoint.

---

## Project Structure

```
src
 ├── controller
 │     AccessReportController
 │
 ├── service
 │     GitHubAccessService
 │
 ├── client
 │     GitHubApiClient
 │
 ├── model
 │     AccessReport
 │     RepositoryAccess
 │     UserAccess
 │
 └── config
       GitHubConfig
```

---

## Notes

* The GitHub token is **never stored in the codebase**.
* All authentication credentials must be supplied through environment variables.
* The system supports organizations with large numbers of repositories using paginated GitHub API requests.

---

## Run the project

1. Clone repository
git clone <repo-url>

2. Set GitHub token
export GITHUB_TOKEN=your_token

3. Run backend
./gradlew bootRun

4. Open API
http://localhost:3001/api/v1/access-report?org=<organization>

## Author

Akshat Mishra

