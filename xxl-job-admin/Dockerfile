# syntax=docker/dockerfile:1
# 多阶段构建：VM 无需装 JDK/Maven，镜像内从源码编译。
# 构建上下文必须是仓库根（docker compose 已按 context: . 配置）。

# ---------- build stage ----------
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /build
COPY . .
# 强制 flag：
#   -P '!release'                  关掉默认激活的 release profile（否则只构建 core）
#   -Dmaven.compiler.parameters=true  本 fork 编译必带（否则登录报 -parameters 参数名错）
#   -DskipTests                    跳过测试（root pom 已 maven.test.skip=true，双保险）
#   -pl xxl-job-core,xxl-job-admin -am  构建 core + admin（-am 连带上游依赖）
RUN mvn -B -q clean package \
      -P '!release' \
      -Dmaven.compiler.parameters=true \
      -DskipTests \
      -pl xxl-job-core,xxl-job-admin -am

# ---------- runtime stage ----------
FROM eclipse-temurin:17-jre
LABEL maintainer="fork-deploy"

ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone \
    && apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY --from=builder /build/xxl-job-admin/target/xxl-job-admin-*.jar /app.jar

EXPOSE 8080

# JAVA_OPTS 必须在 -jar 之前（原 Dockerfile 写在 -jar 之后，非空时会被当成 jar 路径导致启动失败）
ENTRYPOINT ["sh","-c","java $JAVA_OPTS -jar /app.jar $PARAMS"]
