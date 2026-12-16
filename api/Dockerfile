# construccion
# ---------- Etapa 1: construcción
FROM maven:3.9-eclipse-temurin-21 AS construccion
WORKDIR /src
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY . .
ARG VERSION=1.0.0
RUN mvn -B package -DskipTests -Drevision=${VERSION} \
 && cp target/gestor-tareas-${VERSION}.jar /src/app.jar

# ---------- Etapa 2: ejecución
FROM eclipse-temurin:21-jre
ARG VERSION=1.0.0
LABEL org.opencontainers.image.title="mi-api" \
org.opencontainers.image.description="Una API Spring Boot" \
org.opencontainers.image.version="${VERSION}" \
org.opencontainers.image.url="davidalmunia/mi-api" 

RUN groupadd --system gestor \
 && useradd --system --gid gestor --home-dir /app --no-create-home gestor
WORKDIR /app
COPY --from=construccion --chown=gestor:gestor /src/app.jar app.jar
RUN mkdir -p /app/datos/adjuntos && chown -R gestor:gestor /app/datos
ENV STORAGE_DIR=/app/datos/adjuntos
VOLUME /app/datos
USER gestor
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=15s --retries=3 \
  CMD ["curl", "-fs", "http://localhost:8080/actuator/health"]
CMD ["java", "-jar", "/app/app.jar"]