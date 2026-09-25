# HelloWorld

A simple Java project built with Gradle.

[![Run HelloWorld and More](https://github.com/david49er-lang/HelloWorld/actions/workflows/build.yaml/badge.svg)](https://github.com/david49er-lang/HelloWorld/actions/workflows/build.yaml)

## Local testing

- calling reusable workflow with parameters
    act -W .github/workflows/reuse_workflow.yaml -e event.json  
- calling reusable workflow with secrets
 act -W .github/workflows/reuse_workflow.yaml -e event.json --secret-file .secrets
- calling repository_dispatch

curl -L \
  -X POST \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer < PAT >" \
  -H "X-GitHub-Api-Version: 2026-03-10" \
  https://api.github.com/repos/DMS-Learnings/HelloWorld/dispatches \
  -d @repo_dispatch.json



## Prerequisites

- Java JDK 8 or higher
- Gradle (or use the included Gradle wrapper)

## Building the Project

To build the project, run:

```bash
./gradlew build
```

On Windows, use:

```bash
gradlew.bat build
```

## Running the Application

To run the HelloWorld application:

```bash
./gradlew run
```

Or execute the built application directly:

```bash
./build/scripts/hello-world
```

On Windows:

```bash
.\build\scripts\hello-world.bat
```

## Project Structure

- `src/main/java/` - Source code directory
- `build/` - Build output directory
- `gradle/` - Gradle wrapper files
- `docker_volume/` - Docker-related configuration

## Building a JAR

To create a distributable JAR file:

```bash
./gradlew jar
```

The JAR will be available in the `build/libs/` directory.

## Docker

This project includes Docker configuration. See `docker_volume/` for related files.

## License

[Add your license information here]

## Contributing

[Add contribution guidelines here]


PR: Commit 2


