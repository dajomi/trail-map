# 개인 시연 배포용 이미지. 빌드와 실행을 나눠 실행 이미지에는 JRE와 JAR만 둔다.

FROM eclipse-temurin:21-jdk AS build
WORKDIR /workspace

# 의존성 계층을 먼저 만들어 소스만 바뀐 재빌드에서 내려받기를 건너뛴다.
COPY gradlew settings.gradle build.gradle ./
COPY gradle ./gradle
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew && ./gradlew --no-daemon dependencies > /dev/null

COPY src ./src
# 테스트는 Testcontainers(Docker)가 필요해 이미지 빌드에서는 제외한다.
RUN ./gradlew --no-daemon bootJar -x test \
    && cp "$(ls build/libs/*.jar | grep -v plain | head -n 1)" /workspace/app.jar

FROM eclipse-temurin:21-jre
RUN useradd --system --create-home --shell /usr/sbin/nologin trailmap
WORKDIR /app
COPY --from=build /workspace/app.jar /app/app.jar
# Terrain 메타데이터(TileJSON, MapLibre source). 타일 본체는 TERRAIN_TILES_URL의 외부 저장소에서 제공한다.
COPY deploy/terrain /app/terrain
ENV TERRAIN_ROOT_PATH=/app/terrain
USER trailmap

# 512MB 인스턴스 기준: 힙을 메모리의 60%로 제한하고 메모리 사용이 적은 GC를 쓴다.
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=60 -XX:+UseSerialGC -Xss512k -Duser.timezone=Asia/Seoul"

# 호스팅이 PORT를 지정하면 그 포트로, 없으면 8080으로 연다.
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "exec java -jar /app/app.jar --server.port=${PORT:-8080}"]
