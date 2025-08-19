# =====================
# Build Stage
# =====================
FROM maven:3.8.7-openjdk-18 AS build
WORKDIR /build

# Copy everything (pom.xml + src/) to ensure Docker sees all needed files
COPY pom.xml .
COPY src/ src/

# Download dependencies first (caches them if unchanged)
RUN mvn dependency:go-offline

# Build the application
RUN mvn clean package -DskipTests

# =====================
# Runtime Stage
# =====================
FROM amazoncorretto:17
WORKDIR /app

# Copy the built JAR from the build stage
COPY --from=build /build/target/*.jar /app/app.jar

# Expose the port Spring Boot will run on
EXPOSE 8088

# =====================
# Environment Variables
# (to be set in Render dashboard or Docker Compose)
# =====================
ENV DB_URL=${DB_URL}
ENV DB_USER=${DB_USER}
ENV DB_PASSWORD=${DB_PASSWORD}
ENV EMAIL_HOST_NAME=${EMAIL_HOST_NAME}
ENV EMAIL_USER_NAME=${EMAIL_USER_NAME}
ENV EMAIL_PASSWORD=${EMAIL_PASSWORD}
ENV JWT_SECRET_KEY=${JWT_SECRET_KEY}
ENV UPLOADS_PATH=/app/uploads

# Create uploads directory
RUN mkdir -p /app/uploads

# =====================
# Run Spring Boot app
# =====================
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
CMD ["--spring.profiles.active=dev"]
