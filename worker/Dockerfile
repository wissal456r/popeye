FROM maven:3-eclipse-temurin-25 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

FROM eclipse-temurin:25-jre

WORKDIR /app

COPY --from=build /app/target/worker-jar-with-dependencies.jar worker.jar

RUN useradd --create-home appuser
USER appuser
EXPOSE 80

CMD ["java", "-jar", "worker.jar"]
