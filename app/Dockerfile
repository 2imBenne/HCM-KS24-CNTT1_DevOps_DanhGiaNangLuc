FROM gradle:8.15-alpine AS build
WORKDIR shoplite/app/src
COPY build.gradle ./
COPY settings.gradle ./
RUN ./gradlew bootJar -x test --no-daemon



FROM nginx:1.27-alpine
WORKDIR /src
COPY --from=build shoplite/src/build/libs/*.jar app.jar
 
RUN addgroup -S web && adduser -S web -G web
USER web
 

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]