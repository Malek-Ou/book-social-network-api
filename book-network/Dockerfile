# =====================
# Build Stage
# =====================
FROM maven:3.8.7-openjdk-18 AS build
WORKDIR /build

# Copy pom.xml and download dependencies
COPY book-network/pom.xml .
RUN mvn dependency:go-offline

# Copy the source code and build the application
COPY book-network/src ./src
RUN mvn clean package -DskipTests

# =====================
# Runtime Stage
# =====================
FROM amazoncorretto:17
WORKDIR /app

# Copy the JAR dynamically from build stage
COPY --from=build /build/target/*.jar /app/app.jar

# Expose the port your Spring Boot app runs on
EXPOSE 8088

# =====================
# Environment Variables
# =====================
ENV DB_URL=${DB_URL}
ENV DB_USER=${DB_USER}
ENV DB_PASSWORD=${DB_PASSWORD}
ENV EMAIL_HOST_NAME=${EMAIL_HOST_NAME}
ENV EMAIL_USER_NAME=${EMAIL_USER_NAME}
ENV EMAIL_PASSWORD=${EMAIL_PASSWORD}
ENV JWT_SECRET_KEY=${JWT_SECRET_KEY}
ENV UPLOADS_PATH=/uploads

# Create uploads directory
RUN mkdir -p uploads

# =====================
# Run Spring Boot app
# =====================
CMD ["java", "-Dspring.profiles.active=dev", "-jar", "/app/app.jar"]
