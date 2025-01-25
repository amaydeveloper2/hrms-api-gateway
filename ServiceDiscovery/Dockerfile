# Base image with Java runtime
FROM openjdk:23-jdk-slim

# Add application JAR to the container
COPY target/ServiceDiscovery-0.0.1-SNAPSHOT.jar /app/service-discovery.jar

# Set the working directory
WORKDIR /app

# Expose the port the service listens on
EXPOSE 8762

# Command to run the application
ENTRYPOINT ["java", "-jar", "service-discovery.jar"]
