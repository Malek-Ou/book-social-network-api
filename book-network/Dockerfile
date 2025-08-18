# Build stage
FROM maven:3.8.7-openjdk-18 AS build
WORKDIR /build
COPY ../pom.xml .
RUN mvn dependency:go-offline
COPY ../src ./src
RUN mvn clean package -DskipTests
# Runtime stage
FROM amazoncorretto:17
WORKDIR /app
COPY --from=build /build/target/book-network-*.jar /app/

EXPOSE 8088

ENV DB_URL=${DB_URL}
ENV DB_USER=${DB_USER}
ENV DB_PASSWORD=${DB_PASSWORD}
ENV EMAIL_HOST_NAME=${EMAIL_HOST_NAME}
ENV EMAIL_USER_NAME=${EMAIL_USER_NAME}
ENV EMAIL_PASSWORD=${EMAIL_PASSWORD}
ENV JWT_SECRET_KEY=${JWT_SECRET_KEY}
ENV UPLOADS_PATH=/app/uploads

# Run the Spring Boot app
CMD java -jar \
    -Dspring.profiles.active=prod \
    -Dspring.datasource.url=${DB_URL} \
    -Dspring.datasource.username=${DB_USER} \
    -Dspring.datasource.password=${DB_PASSWORD} \
    book-network-1.0.2.jar
