# 1️⃣ Use lightweight Java 17 image
FROM eclipse-temurin:17-jdk-alpine

# 2️⃣ Set working directory inside container
WORKDIR /app

# 3️⃣ Copy the Spring Boot JAR into container
COPY target/tech-learn-backend.jar app.jar

# 4️⃣ Expose backend port
EXPOSE 8080

# 5️⃣ Run Spring Boot app
ENTRYPOINT ["java", "-jar", "app.jar"]
