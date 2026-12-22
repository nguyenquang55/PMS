# Build stage
FROM --platform=$BUILDPLATFORM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app

COPY pom.xml .
# Pre-fetch dependencies if possible, continue if offline plugin warning
RUN mvn dependency:resolve -B || true

COPY src ./src
RUN mvn clean package -DskipTests

# Shared runtime stage
FROM eclipse-temurin:17-jre AS runtime-base
ARG REVISION=dev
LABEL org.opencontainers.image.title="pms-backend" \
      org.opencontainers.image.revision="${REVISION}"

ENV REVISION=${REVISION} \
    TZ=Asia/Ho_Chi_Minh \
    JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0 -XX:+UseSerialGC -Xss512k -XX:CICompilerCount=2 -XX:TieredStopAtLevel=1 -Dspring.jmx.enabled=false -Djava.security.egd=file:/dev/./urandom -Djava.io.tmpdir=/tmp -Duser.timezone=Asia/Ho_Chi_Minh"

RUN groupadd --system --gid 10001 app \
    && useradd --system --uid 10001 --gid app --home-dir /app --shell /usr/sbin/nologin app \
    && mkdir -p /app/uploads/attachments \
    && chown -R 10001:10001 /app

WORKDIR /app
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]

# CI runtime stage: reuses JAR pre-packaged with the runner Maven cache (avoids Maven Central 429 in buildx)
FROM runtime-base AS runtime-ci
COPY --chown=10001:10001 target/*.jar app.jar

# Default final stage for standalone local builds (docker build ./backend)
FROM runtime-base AS runtime
COPY --from=build --chown=10001:10001 /app/target/*.jar app.jar
