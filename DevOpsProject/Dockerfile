FROM eclipse-temurin:27
LABEL authors="DELL"
COPY ./target/classes/com /tmp/com
WORKDIR /tmp
ENTRYPOINT ["java", "com.napier.sem.Main"]