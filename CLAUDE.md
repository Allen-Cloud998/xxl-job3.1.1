# CLAUDE.md

本文件是给「在本仓库**代码层**做修改」的快速上手规范：架构在哪、代码怎么写才贴合原项目、构建为什么必须带两个 flag、有哪些坑。先读「**改动对照表**」和「**常见坑**」即可动手。

> 运行/部署/本机环境（MySQL、JVM 参数、启动脚本）见项目根的运行说明；产品功能见 `README.md`。本文只管「改代码」。

---

## 1. 项目概述

本项目是 [xxl-job](https://github.com/xuxueli/xxl-job)（分布式任务调度框架）的 fork，当前版本 **3.1.1**。两部分：

- **调度中心 admin**：Web 控制台 + 调度引擎，负责定时触发、路由、日志汇总、失败告警。
- **执行器 executor**：业务方接入，承载真正执行的作业（Job Handler）。

技术栈：Maven 坐标 `com.xuxueli:xxl-job:3.1.1`，**Java 17**，**Spring Boot 3.5.3 / Spring Framework 6**（jakarta 命名空间，如 `jakarta.servlet.*`、`jakarta.annotation.Resource`），MyBatis（mybatis-spring-boot-starter），内嵌 Tomcat，前端 FreeMarker + jQuery + AdminLTE。**无 xxl-tool 依赖**——返回类型、HTTP 工具都是本项目自带。

---

## 2. 模块结构与依赖

```
xxl-job (root pom, version 3.1.1)
├── xxl-job-core                     ← RPC + 执行器 + 内嵌服务（被下面两者依赖）
├── xxl-job-admin                    ← 调度中心 + Web UI（依赖 core）
└── xxl-job-executor-samples (pom)   ← 接入示例（都依赖 core）
    ├── xxl-job-executor-sample-frameless      ← 纯 Java（非 Spring）
    ├── xxl-job-executor-sample-springboot      ← Spring Boot 演示（最常用样板）
    └── xxl-job-executor-sample-springboot-ai   ← Spring AI
```

**关键入口类：**

| 模块 | 入口 | 说明 |
|------|------|------|
| admin | `xxl-job-admin/.../XxlJobAdminApplication.java` | `@SpringBootApplication`，main 类 |
| admin | `.../admin/core/conf/XxlJobAdminConfig.java` | 单例 + `InitializingBean`，启动 `XxlJobScheduler`（调度后台线程） |
| admin | `.../admin/core/scheduler/XxlJobScheduler.java` | 调度引擎入口，由上面的 config 启动 |
| core | `.../core/executor/XxlJobExecutor.java`（`impl/XxlJobSpringExecutor.java`） | 执行器核心；Spring 接入用 `XxlJobSpringExecutor` |
| core | `.../core/server/EmbedServer.java` | 执行器内嵌 HTTP 服务 |
| sample | `xxl-job-executor-sample-springboot/.../XxlJobExecutorApplication.java` | `@SpringBootApplication` 示例 |

---

## 3. 构建与运行（通用形式）

**必备构建命令**（改完代码重新打包）：

```bash
mvn -B clean install -DskipTests \
  -pl xxl-job-core,xxl-job-admin -am \
  -P '!release' -Dmaven.compiler.parameters=true
```

要连示例执行器一起构建，把 `xxl-job-executor-samples/xxl-job-executor-sample-springboot` 加进 `-pl`。两个 flag **强制**，原因见「常见坑」。

运行后：admin 端口 **8080**，context-path **`/xxl-job-admin`**；默认账号 `admin / 123456`（密码 **MD5**）。

---

## 4. 代码规范（核心）

> 总原则：**先在仓库里找最接近的既有实现，照它的包位置、注解、返回类型、命名来写**，不引入新风格。

### 4.1 返回类型

| 方法类型 | 返回 | 说明 |
|---|---|---|
| 写操作（add/update/delete/trigger/start/stop…） | `ReturnT<String>` | `core/biz/model/ReturnT` |
| 列表/分页（pageList） | `Map<String,Object>` | DataTables 约定（`recordsTotal`/`recordsFiltered`/`data`） |
| 页面 | `String` | FreeMarker 视图名，如 `"jobinfo/jobinfo.index"` |

**本项目没有 `Response<T>` / `PageModel` / xxl-tool**——别引用不存在的类。

`ReturnT` 用法（构造器：`ReturnT(T content)` 置 code=200；`ReturnT(int,String)` 置 code+msg）：

```java
return ReturnT.SUCCESS;                              // 成功(code=200, content=null)
return new ReturnT<>(data);                          // 成功带 content
return new ReturnT<>(ReturnT.FAIL_CODE, "失败原因");  // 失败(code=500 + msg)
// 常量：SUCCESS_CODE=200、FAIL_CODE=500、SUCCESS、FAIL
```

### 4.2 admin 分层（扁平结构）

```
com.xxl.job.admin
├── controller/                 ← Web 控制器（+ interceptor/、annotation/、resolver/）
├── service/   (+ impl/)        ← 接口在 service/，@Service 实现在 impl/
├── dao/                        ← MyBatis @Mapper 接口
└── core/
    ├── model/                  ← 实体（XxlJobInfo / XxlJobGroup / ...）
    ├── conf/XxlJobAdminConfig  ← 单例配置入口
    ├── exception/XxlJobException
    ├── thread/                 ← 调度后台线程
    ├── trigger/ route/ alarm/  ← 触发 / 路由 / 告警
    ├── scheduler/              ← XxlJobScheduler
    └── util/                   ← I18nUtil / JacksonUtil / FtlUtil / CookieUtil
```

> 注意：3.1.1 是**扁平结构**，没有 `business/` vs `framework/` 的划分（那是更新版本才有的）。

### 4.3 注入与 Controller 写法

- Controller 用 `@Controller` + `@RequestMapping`，返回 JSON 的方法加 `@ResponseBody`（**不要用 `@RestController`**）。
- 依赖注入统一用 `@Resource`，且是 **`jakarta.annotation.Resource`**（Spring 6 jakarta 命名空间，不是 `javax.annotation.Resource`）。
- Service：接口在 `service/`，`@Service` 标在 `service/impl/` 实现类。
- Mapper：`dao/XxxDao`（`@Mapper`）+ `resources/mybatis-mapper/XxxMapper.xml`，XML 的 `namespace` 对齐接口全限定名。

Controller 骨架（视图 / 列表 / 写操作 / 免登录 四种方法，照抄 `JobInfoController`）：

```java
import com.xxl.job.admin.controller.annotation.PermissionLimit;
import com.xxl.job.admin.controller.interceptor.PermissionInterceptor;
import com.xxl.job.admin.core.exception.XxlJobException;
import com.xxl.job.admin.core.model.XxlJobUser;
import com.xxl.job.admin.core.util.I18nUtil;
import com.xxl.job.admin.service.XxlJobService;
import com.xxl.job.core.biz.model.ReturnT;
import jakarta.annotation.Resource;                 // ← jakarta，不是 javax
import jakarta.servlet.http.HttpServletRequest;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseBody;
import java.util.Map;

@Controller
@RequestMapping("/foo")
public class FooController {
    private static Logger logger = LoggerFactory.getLogger(FooController.class);   // 代码里非 final

    @Resource
    private XxlJobService xxlJobService;

    @RequestMapping                                 // 页面：返回视图名（不加 @ResponseBody）
    public String index() { return "foo/foo.index"; }

    @RequestMapping("/pageList")
    @ResponseBody
    public Map<String, Object> pageList(           // 列表 → Map（DataTables）
            @RequestParam(value = "start", required = false, defaultValue = "0") int start,
            @RequestParam(value = "length", required = false, defaultValue = "10") int length) {
        return xxlJobService.pageList(start, length);
    }

    @RequestMapping("/add")
    @ResponseBody
    public ReturnT<String> add(HttpServletRequest request) {     // 写操作 → ReturnT
        XxlJobUser loginUser = PermissionInterceptor.getLoginUser(request);
        PermissionInterceptor.validJobGroupPermission(request, 0);
        return xxlJobService.add(...);
    }

    @PermissionLimit(limit = false)                 // 免登录公开接口
    @RequestMapping("/public")
    @ResponseBody
    public ReturnT<String> publicApi() { return ReturnT.SUCCESS; }
}
```

DAO 接口骨架（照抄 `dao/XxlJobInfoDao`）：

```java
@Mapper
public interface XxlJobInfoDao {
    public List<XxlJobInfo> pageList(@Param("offset") int offset, @Param("pagesize") int pagesize, @Param("jobGroup") int jobGroup);
    public int pageListCount(@Param("offset") int offset, @Param("pagesize") int pagesize);
    public int save(XxlJobInfo info);
    public XxlJobInfo loadById(@Param("id") int id);
    public int update(XxlJobInfo info);
    public int delete(@Param("id") long id);
}
```

Mapper XML 头部（namespace 对齐接口、下划线列→驼峰、`t.` 别名）：

```xml
<mapper namespace="com.xxl.job.admin.dao.XxlJobInfoDao">
    <resultMap id="XxlJobInfo" type="com.xxl.job.admin.core.model.XxlJobInfo">
        <result column="job_group" property="jobGroup"/>
    </resultMap>
    <sql id="Base_Column_List"> t.id, t.job_group, t.job_desc </sql>
    <select id="pageList" resultMap="XxlJobInfo">
        SELECT <include refid="Base_Column_List"/> FROM xxl_job_info AS t LIMIT #{offset}, #{pagesize}
    </select>
</mapper>
```

### 4.4 日志

```java
private static Logger logger = LoggerFactory.getLogger(XxxService.class);   // 代码里非 final
```

**作业内日志用 `XxlJobHelper.log(...)`**（写入执行器日志文件、能在 admin 日志页查看），**不要**用 slf4j 打作业进度日志。两者别混。

### 4.5 异常与校验

- 业务校验失败：`throw new XxlJobException(I18nUtil.getString(msgKey))`。
- 由全局 `controller/resolver/WebExceptionResolver` 统一兜底处理（无需每个方法自己 try/catch）。
- i18n 文案一律走 `I18nUtil.getString("key")`。

### 4.6 命名

- 实体：`XxlJob*`（`XxlJobInfo` / `XxlJobGroup` / `XxlJobLog` / `XxlJobUser`）。
- DAO：`XxlJob*Dao`；Service：`XxlJobService`(+`Impl`)；Controller：`Job*Controller`；后台线程：`Job*Helper`；枚举：`*Enum`；工具：`*Util`。
- 常量集中在 `core/.../constant` 系列。

---

## 5. 改动对照表（新增/修改时照抄这些样板）

| 要做的事 | 照抄这个既有文件 |
|---------|----------------|
| 新增 **admin 业务接口**（增删改查） | `controller/JobInfoController.java`（`@Controller`+`@Resource`，`@ResponseBody` 返 `ReturnT`/`Map`）→ `service/XxlJobService` + `service/impl/XxlJobServiceImpl` → `dao/XxlJobInfoDao`(`@Mapper`) → `mybatis-mapper/XxlJobInfoMapper.xml` → `templates/jobinfo/jobinfo.index.ftl` |
| 新增 **数据表** | 改 `doc/db/tables_xxl_job.sql`（手动 SQL，无 Flyway）→ 仿 `core/model/XxlJobInfo.java` 建实体 → dao 接口 + XML |
| 新增 **执行器作业处理器** | `xxl-job-executor-sample-springboot/.../service/jobhandler/SampleXxlJob.java`（`@Component` + `@XxlJob("name")`，方法返回 `void`，用 `XxlJobHelper.log/handleSuccess/handleFail`） |
| 新增 **前端页面/功能** | `templates/{jobinfo,jobgroup,joblog,jobcode,user,common}/*.ftl` + `static/` 下对应 JS（前端无构建步骤） |
| 改 **Admin↔Executor RPC** | 同时改 `core/biz/{ExecutorBiz,AdminBiz}.java` 接口 + 两端实现（`core/biz/impl/ExecutorBizImpl`、`admin/service/impl/AdminBizImpl`）+ 客户端（`core/biz/client/{ExecutorBizClient,AdminBizClient}`）+ `core/biz/model/` 请求响应对象；admin 侧入口 `controller/JobApiController` |
| 新增 **i18n 文案** | 三个文件都加同一个 key：`resources/i18n/message_{zh_CN,zh_TC,en}.properties`；代码用 `I18nUtil.getString(key)` |
| 改 **登录/鉴权** | `controller/interceptor/PermissionInterceptor` + 方法上标 `controller/annotation/@PermissionLimit`；分组级权限用 `PermissionInterceptor.validJobGroupPermission(request, jobGroup)` |

---

## 6. 执行器侧（写 Job Handler 必读）

作业处理器 = 在 Spring `@Component` 的方法上标 `@XxlJob("handler名")`：

```java
@Component
public class SampleXxlJob {
    private static final Logger logger = LoggerFactory.getLogger(SampleXxlJob.class);

    @XxlJob("demoJobHandler")
    public void demoJobHandler() throws Exception {   // 返回 void
        XxlJobHelper.log("XXL-JOB, Hello World.");    // 作业日志（进执行器日志文件）
        // 默认成功；显式标记：XxlJobHelper.handleSuccess() / handleFail("原因")
    }
}
```

- 方法**返回 `void`**。成功 = 正常返回；失败 = 调 `XxlJobHelper.handleFail(...)` 或抛异常。
- 由 `XxlJobSpringExecutor` 启动时扫描 `@XxlJob` 注册，无需手动登记。
- 执行器配置（`application.properties`）：`xxl.job.admin.addresses`、`xxl.job.executor.{appname,port,logpath,logretentiondays}`、`xxl.job.accessToken`（须与 admin 一致）。

---

## 7. 架构要点（改调度 / RPC 必读）

**Admin ↔ Executor 通信**：HTTP + JSON，走本项目自带的 `core/util/XxlJobRemotingUtil`（`postBody`）。鉴权头 `XXL-JOB-ACCESS-TOKEN`，两端配置一致才能通信。

- **Executor 端**：`core/server/EmbedServer.java` 处理 `/beat` `/idleBeat` `/run` `/kill` `/log`，实现 `core/biz/impl/ExecutorBizImpl`。
- **Admin 端 RPC 入口**：`admin/controller/JobApiController.java`（`@RequestMapping("/api/{uri}")`，校验 accessToken，路由到 `callback/registry/registryRemove`）。
- **契约**：`core/biz/ExecutorBiz`（admin→executor）、`core/biz/AdminBiz`（executor→admin）+ `core/biz/model/` 的 param/result 对象。**改协议 = 接口 + 两端实现 + 客户端 + model 一起改。**

**调度核心**（`XxlJobAdminConfig` 启动 `XxlJobScheduler`，拉起一组后台线程，都在 `core/thread/`）：
- `JobScheduleHelper`：扫库预读未来任务塞时间环 + 消费时间环触发。
- `JobTriggerPoolHelper`：快/慢两个触发线程池。
- `JobRegistryHelper`：监听执行器注册（心跳 30s、超时 90s）。
- `JobCompleteHelper`：处理执行器回调结果。
- `JobFailMonitorHelper`：失败告警（邮件）。
- `JobLogReportHelper`：日志日报聚合。
- misfire 策略 `DO_NOTHING` / `FIRE_ONCE_NOW`；阻塞策略见 `ExecutorBlockStrategyEnum`。

---

## 8. 数据库

- **无 Flyway/Liquibase**，纯手动 SQL：`doc/db/tables_xxl_job.sql`。改表 = 改这份脚本 + model + dao + XML。
- 8 张表：`xxl_job_group`（执行器分组）、`xxl_job_registry`（注册）、`xxl_job_info`（任务）、`xxl_job_logglue`（GLUE 版本）、`xxl_job_log`（执行日志）、`xxl_job_log_report`（日报）、`xxl_job_lock`（调度锁）、`xxl_job_user`（用户）。
- 表名 `xxl_job_*` 下划线；列 `job_group`/`trigger_status` 等下划线对齐 Java 驼峰；索引前缀 `I_`。
- **建库注意**：该 SQL 头部硬编码了 `CREATE database ... xxl_job` + `use xxl_job;`。若要换库名（如 `xxl_job_311`），需先剥掉这两行再导入。

---

## 9. 前端（admin Web UI）

- **无前端构建步骤**：jQuery + AdminLTE + Bootstrap 直接提交在 `xxl-job-admin/src/main/resources/static/`，没有 `package.json`/webpack。**不要引入 npm 构建链**。
- 页面用 **FreeMarker `.ftl`**：`resources/templates/{jobinfo,jobgroup,joblog,jobcode,user,common}/`。
- 改页面要**同时**改对应 `.ftl` 与 `static/` 下 JS。

---

## 10. 测试

- **测试默认跳过**：root pom 设 `<maven.test.skip>true</maven.test.skip>`（第 26 行），CI 也只 `package` 不跑测试。
- 框架：JUnit 5 + Spring Boot Test + MockMvc；测试在 `xxl-job-admin/src/test/`（controller / dao / core/util / adminbiz / executorbiz）和 `xxl-job-core/src/test/`。
- 临时跑测试：

  ```bash
  mvn test -Dmaven.test.skip=false -pl <module> -P '!release' -Dmaven.compiler.parameters=true
  ```

---

## 11. 权限与鉴权

- **Web 登录/鉴权**：`controller/interceptor/PermissionInterceptor` 拦截；登录态走 cookie。免登录接口在方法上标 `@PermissionLimit(limit=false)`，管理员专属标 `@PermissionLimit(adminuser=true)`（不标 = 默认 `limit=true` 需登录、普通用户可访问）。
- **登录端点**：`POST /login`（`IndexController`，表单 `userName=admin&password=123456`，密码 MD5）。
- **用户/权限**：`XxlJobUser.role`（0=普通、1=管理员）、`permission`（逗号分隔的 jobGroup id）；分组级校验 `PermissionInterceptor.validJobGroupPermission(request, jobGroup)`。
- **RPC（admin↔executor）**：双向校验 `xxl.job.accessToken`，两边一致才能通信。

---

## 12. Git 与提交约定

- commit message 沿用历史风格（conventional commits，中英文均可），如 `refactor(i18n): ...` / `docs: ...`。
- **不要提交** JVM 崩溃日志 `hs_err_pid*.log` / `replay_pid*.log`（OOM 产物）——建议加入 `.gitignore`。
- `target/`、IDE 文件已在 `.gitignore`。

---

## 13. 常见坑（务必先读）

1. **构建必须 `-P '!release'` + `-Dmaven.compiler.parameters=true`**：
   - `release` profile `activeByDefault=true`，会跑 `maven-gpg-plugin:sign`（无 GPG key 必失败），且**只构建 `xxl-job-core`**（不含 admin/samples）。
   - `-parameters` 编译选项**只存在于该 profile 内**；不手动加 → Spring 无法绑定未命名控制器参数 → 登录报 `IllegalArgumentException: Name for argument ... not specified ... '-parameters' flag`。
2. **这是 Spring Boot 3.5.3 / Spring 6**（jakarta 命名空间，`jakarta.servlet.*`、`jakarta.annotation.Resource`）。拷外部老示例（`javax.*` / Spring Boot 2.x）前先确认 API 是否还在。
3. **返回类型**：写操作用 `ReturnT<String>`、列表用 `Map`、作业处理器返回 `void`。本项目**没有** `Response<T>`/xxl-tool，别引用。
4. **作业内日志用 `XxlJobHelper.log`**，普通业务用 slf4j logger，别混。
5. **改 RPC 协议是跨 core + 两端的改动**：`biz` 接口 + Admin 实现(`AdminBizImpl`) + Executor 实现(`ExecutorBizImpl`) + client + model 一起改，否则序列化对不上。
6. **调度入口**：`XxlJobAdminApplication` 是 main 类；真正启动调度线程的是 `XxlJobAdminConfig`（单例）→ `XxlJobScheduler`。别找错入口。
7. **建库脚本硬编码库名** `xxl_job`（见第 8 节），换库名要先剥掉 `CREATE database`/`use` 两行。
