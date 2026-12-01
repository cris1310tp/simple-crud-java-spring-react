# Etapa 1: Compilación con Gradle y JDK 8
FROM gradle:6.9-jdk8 AS builder
WORKDIR /app
COPY . .
RUN chmod +x gradlew && ./gradlew clean build -x test

# Etapa 2: Ejecución ligera con JRE 8
FROM eclipse-temurin:8-jre-alpine
WORKDIR /app
COPY --from=builder /app/build/libs/simple-crud-api-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
