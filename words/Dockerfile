FROM maven:3-eclipse-temurin-25 AS build

WORKDIR /app

# 1. Copier le fichier des dépendances
COPY pom.xml .

# 2. Télécharger les dépendances
RUN mvn dependency:go-offline -B

# 3. Copier le code Java
COPY src ./src

# 4. Compiler l'application
RUN mvn package -DskipTests -B

FROM eclipse-temurin:25-jre-alpine

WORKDIR /app

COPY --from=build /app/target/words.jar .
COPY --from=build /app/target/dependency ./dependency

EXPOSE 8080

CMD ["java", "-Xmx8m", "-Xms8m", "-jar", "words.jar"]