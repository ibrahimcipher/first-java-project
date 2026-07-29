# First Java Project

A minimal Java 21 console application for Linux L2 escrow verification. It uses Maven to compile an executable JAR in the pinned `debian:12.11-slim` container.

## Project files

- `src/main/java/com/example/Main.java` contains the application.
- `pom.xml` targets Java 21 and sets `com.example.Main` as the JAR main class.
- `java-manifest.json` defines the Linux L2 build and verification workflow.

## Build and run

The manifest installs Microsoft Build of OpenJDK 21 (`msopenjdk-21`), Maven, and all bootstrap system packages. It then runs:

```sh
mvn clean package
cp target/FirstJavaProject.jar /tmp/FirstJavaProject.jar
java -jar /tmp/FirstJavaProject.jar
```

Network access is enabled for the Debian and Microsoft apt repositories and for Maven plugin downloads.

## Verification

The runtime output must be exactly:

```text
Hello, Java is working!
```

The root `objective-c-manifest.json` is a read-only schema reference and is not part of this Java project's build.
