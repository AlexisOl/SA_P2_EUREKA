FROM bellsoft/liberica-openjdk-alpine:21.0.3

WORKDIR /app

COPY target/mcsv-eureka.jar /app/mcsv-eureka.jar

EXPOSE 8765

ENTRYPOINT ["java", "-jar", "mcsv-eureka.jar"]
