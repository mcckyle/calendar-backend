![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F)
![License](https://img.shields.io/badge/License-MIT-blue)

# Saint Louis Events Backend

A lightweight Spring Boot service that securely connects Saint Louis Events to the Ticketmaster Discovery API.

The backend provides a dedicated event endpoint, protects the Ticketmaster API key, caches upstream responses, and centralizes external API error handling.

## Architecture

```text
┌─────────────────────────┐
│   Saint Louis Events    │
│      React / Vite       │
└────────────┬────────────┘
             │
             │ GET /api/events
             ▼
    ┌─────────────────────┐
    │  Spring Boot API    │
    │                     │
    │   Event Service     │
    │         │           │
    │         ▼           │
    │ Ticketmaster Client │
    │         │           │
    │         ▼           │
    │   Caffeine Cache    │
    └────────┬────────────┘
             │
             ▼
┌────────────────────────────┐
│   Ticketmaster Discovery   │
│            API             │
└────────────────────────────┘
 ```

The service provides a clear boundary between the frontend and external event data, keeping
API credentials server-side.

## Features

- **Ticketmaster integration** - Retrieve event data through the Discovery API.
- **REST endpoint** - Provides a focused `/api/events` endpoint for the frontend.
- **Response caching** - Uses Caffeine to reduce repeated Ticketmaster requests.
- **Centralized error handling** - Translate upstream failures into consistent application responses.
- **Environment-based configuration** - Keeps API credentials outside source control.
- **Docker support** - Build and run the service in a container.
- **Render deployment** - Includes deployment configuration through `render.yml`.

## Technology

| Area | Technology |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 3.x |
| HTTP client | Spring `RestTemplate` |
| Caching | Spring Cache and Caffeine |
| Build system | Gradle |
| Containerization | Docker |
| Deployment | Render |

## API Reference

### Retrieve Events

```http
GET /api/events
```

Returns events for the requested city and date range.

#### Query Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `city` | City to search for events | `Saint Louis` |
| `start` | Inclusive starting date (YYYY-MM-DD) | `2026-08-03` |
| `end` | Ending date (YYYY-MM-DD)| `2026-08-09` |

Example request:

```text
GET /api/events?city=Saint%20Louis&start=2026-08-03&end=2026-08-09
```

The response contains event data returned by the Ticketmaster Discovery API.

## Configuration

The application requires a Ticketmaster API key.

Set the following environment variable:

```text
TICKETMASTER_API_KEY=your_api_key_here
```

The application reads the value through its configuration:

```properties
ticketmaster.api.key=${TICKETMASTER_API_KEY}
```

Never commit an actual API key or other credentials to source control.

## Caching

Ticketmaster responses are cached using Spring Cache and Caffeine.

| Setting | Value |
| --- | --- |
| Cache name | events|
| Maximum entries | 250|
| Expiration | 10 minutes after write|

Cache keys are based on the requested city and date range:

```bash
city_start_end
```

Example:

```bash
Saint Louis_2026-08-03_2026-08-09
````

This reduces unnecessary requests when the same event range is requested repeatedly.

## Error Handling

The backend handles upstream and application errors centrally.

Supported error categories include:
- Ticketmaster client errors
- Ticketmaster server errors
- Connection and timeout failures
- Unexpected application errors

Error responses include a timestamp and an appropriate HTTP status, allowing the frontend to
handle failed requests consistently.

Example response:

```bash
{
  "timestamp": "2026-08-03T12:00:00",
  "error": "Ticketmaster API returned server error: 500 INTERNAL_SERVER_ERROR"
}
````

## Getting Started

### Prerequisites

- Java 17
- Docker (optional)

### Installation

Clone the repository:

```bash
git clone https://github.com/mcckyle/calendar-backend.git
cd calendar-backend
```

Start the application using the Gradle wrapper:

```bash
./gradlew bootRun
```

The API will be available at

```text
http://localhost:8080
```

### Test the Endpoint:

```text
http://localhost:8080/api/events?city=Saint%20Louis&start=2026-08-03&end=2026-08-09
```

Make sure TICKETMASTER_API_KEY is configured before starting the application.

## Docker

Build the container image:

```bash
docker build -t calendar-backend .
```

Run the container:

```bash
docker run \
  -e TICKETMASTER_API_KEY=your_api_key \
  -p 8080:8080 \
  calendar-backend
```

The API will be available at:

```bash
http://localhost:8080
```

## Deployment

The repository includes a `render.yml` configuration for deployment on Render.

Configure the following environment variable in the deployment environment:

```text
TICKETMASTER_API_KEY
```

Store the API key as a secret environment variable. Do not include it in the repository or
container image.

## Project Structure

```text
calendar-backend/
├── src
│    └── main
│        ├── java
│        │   └── ...
│        │       ├── controller/
│        │       ├── service/
│        │       ├── client/
│        │       ├── config/
│        │       └── exception/
│        │
│        └── resources/
├── Dockerfile
├── render.yml
├── build.gradle
├── gradlew
├── gradlew.bat
├── settings.gradle
├── LICENSE
└── README.md
```

## Frontend

This service powers the **Saint Louis Events** React application:

- **Frontend repository**: [mcckyle/the-calendar](https://github.com/mcckyle/the-calendar)
- **Live application**: [mcckyle.github.io/the-calendar](https://mcckyle.github.io/the-calendar/)
- 
## Development Principles

The backend intentionally maintains a small public API.

It handles external communication, credential protection, response caching, error translation,
and deployment configuration while allowing the frontend to remain focused on the calendar
experience.

## License

Saint Louis Events Backend is available under the [MIT License](./LICENSE).