# =====================
# Build Stage
# =====================
FROM maven:3.8.7-openjdk-18 AS build
WORKDIR /build

# Copy only pom.xml first to cache dependencies
COPY pom.xml .
RUN mvn dependency:go-offline

# Copy the source code and build the application
COPY src ./src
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
# Environment Variables (set in Render dashboard)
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
CMD java -jar \
    -Dspring.profiles.active=prod \
    -Dspring.datasource.url=${DB_URL} \
    -Dspring.datasource.username=${DB_USER} \
    -Dspring.datasource.password=${DB_PASSWORD} \
    /app/app.jar
