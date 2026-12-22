# Build stage
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn package -DskipTests -B

# Runtime stage (full glibc JRE supports headless ImageIO/AWT for photo re-encoding)
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/portal-backend-0.1.0.jar app.jar
ENV SERVER_ADDRESS=0.0.0.0
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "java -Djava.awt.headless=true -Dserver.port=${PORT:-8080} -jar app.jar"]
