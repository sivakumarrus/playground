# healthcheck-demo

Simple Spring Boot Gradle project with a `/health` endpoint.

Requirements
- Java 17+
- Gradle (or use the Gradle wrapper)

Run (generate wrapper if you don't have it):

```powershell
gradle wrapper --gradle-version 8.6
./gradlew bootRun
```

Or run with local Gradle:

```powershell
gradle bootRun
```

Endpoints
- `/health` — returns `{ "status": "UP" }`
- `/actuator/health` — actuator health (requires actuator; available)

