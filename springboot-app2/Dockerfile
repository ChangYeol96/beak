# Gradle을 사용하여 애플리케이션 빌드
FROM gradle:7.6.1-jdk17 AS build2
WORKDIR /app2
COPY . .
RUN gradle bootJar
# springboot-app을 linux app디렉터리에 jar파일로 만들어 줌
# 인텔리제이에서 하면 굳이 jar 파일 안만들어도됨 상위 코드 안써도 됨.

# 빌드된 JAR 파일을 실행
FROM openjdk:17-jdk-slim
WORKDIR /app2
# build 별칭을 가져와서 jar파일로 만들어라
COPY --from=build2 /app2/build/libs/*.jar app2.jar
ENTRYPOINT ["java", "-jar", "app2.jar"]

