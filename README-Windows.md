# StudyRooms on Windows

Install a Java 21 JDK and Docker Desktop with Linux containers. Start Docker
Desktop and open PowerShell in the folder containing pom.xml. Check that
JAVA_HOME points to the JDK and that both Java commands report version 21.

```powershell
java -version
javac -version
docker compose version
.\mvnw.cmd -version
```

The wrapper downloads Maven on first use. The first build also needs internet
access. No system Maven installation is needed.

## Configure PostgreSQL

On first setup, create a local file and edit it before starting the database.

```powershell
if (!(Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

Replace the database and user placeholders with simple names such as
studyrooms and studyrooms_app. Choose a unique local password. Use simple
unquoted KEY=value lines with no spaces around the equals sign. A long random
alphanumeric password avoids Compose interpolation. Keep .env private.
Leave the host as localhost. If port 5432 is busy, change POSTGRES_PORT
to a free port such as 5433.

## Start the application

Run the following in each new PowerShell session. Compose reads .env
automatically. The loop also sets the variables for Spring Boot in this shell.

```powershell
Get-Content .env | ForEach-Object {
    if ($_ -match '^(POSTGRES_(DB|USER|PASSWORD|HOST|PORT))=(.+)$') {
        Set-Item -Path "Env:$($Matches[1])" -Value $Matches[3]
    }
}
docker compose up -d --wait
docker compose ps
.\mvnw.cmd spring-boot:run
```

Wait for PostgreSQL to be healthy before running Maven. Open
[StudyRooms](http://localhost:8080/) and check
[health](http://localhost:8080/actuator/health) for {"status":"UP"}.
If the database fails to start, inspect `docker compose logs postgres`.
The named volume retains its initial credentials across restarts. Editing
.env alone does not reset an existing database password.

## Test and stop

Press Ctrl+C to stop Spring Boot. Stop the container while keeping the volume,
then build and run the tests. The tests do not need PostgreSQL or .env.

```powershell
docker compose down
.\mvnw.cmd clean verify
```

The executable JAR is written to target/.
