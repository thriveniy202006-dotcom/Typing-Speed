FROM eclipse-temurin:21-jdk

WORKDIR /app

COPY src/main/java/app/Main.java src/main/java/app/Main.java

RUN mkdir -p bin && javac -d bin src/main/java/app/Main.java

EXPOSE 8080

CMD ["java", "-cp", "bin", "app.Main"]
