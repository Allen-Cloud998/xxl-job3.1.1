# syntax=docker/dockerfile:1
# 多阶段构建：执行器示例是 Java 17 / Spring Boot 3.5.3（原 openjdk:8-jre-slim 跑不起来，已修正）。
# 构建上下文必须是仓库根（docker compose 已按 context: . 配置）。

# ---------- build stage ----------
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /build
COPY . .
RUN mvn -B -q clean package \
      -P '!release' \
      -Dmaven.compiler.parameters=true \
      -DskipTests \
      -pl xxl-job-core,xxl-job-executor-samples/xxl-job-executor-sample-springboot -am

# ---------- runtime stage ----------
FROM eclipse-temurin:17-jre
LABEL maintainer="fork-deploy"

ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

WORKDIR /app
COPY --from=builder /build/xxl-job-executor-samples/xxl-job-executor-sample-springboot/target/xxl-job-executor-sample-springboot-*.jar /app.jar

# 9999 = xxl-job RPC 端口（admin 回调执行器用）
EXPOSE 9999

ENTRYPOINT ["sh","-c","java $JAVA_OPTS -jar /app.jar $PARAMS"]
