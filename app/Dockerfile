# Giai doan 1: Build ung dung bang image co san Gradle va JDK 17
FROM gradle:8.10-jdk17-alpine AS builder
WORKDIR /workspace

# Copy cau hinh Gradle truoc de tan dung layer cache
COPY gradlew settings.gradle build.gradle ./
COPY gradle ./gradle
RUN chmod +x gradlew

# Copy ma nguon va dong goi file shoplite.jar
COPY src ./src
RUN ./gradlew bootJar --no-daemon -x test

# Giai doan 2: Image chay cuoi cung - chi co JRE 17 va file jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Tao user thuong co dung UID 1001 (khong phai root)
RUN addgroup -g 1001 appgroup && adduser -D -u 1001 -G appgroup appuser

# Copy duy nhat file jar tu giai doan builder va gan quyen cho UID 1001
COPY --from=builder --chown=1001:1001 /workspace/build/libs/shoplite.jar /app/shoplite.jar

# Chuyen sang user UID 1001
USER 1001

# Cho phep truyen phien ban luc build (--build-arg APP_VERSION=...) cho Muc 4.3.4d
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
