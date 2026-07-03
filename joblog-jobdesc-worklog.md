# 调度日志新增「任务描述」列 — 改动与测试记录

| 项 | 值 |
|---|---|
| 日期 | 2026-07-03 |
| 仓库 | `E:\xxl-job3.1.1`（xxl-job 3.1.1 fork） |
| 分支 | `feat/joblog-jobdesc-column`（基于 `main` / `eeafacaf`） |
| 提交 | `b6dc2b76` |
| 改动量 | 4 文件，+14 / −1 |

---

## 1. 需求

调度日志页（`joblog`）原列表只显示「任务ID」，运维排查时看不出对应哪个业务任务，必须点进任务管理对照 ID。
目标：在「任务ID」列后面新增一列「任务描述」（取自任务管理表 `xxl_job_info.job_desc`），方便一眼定位任务。

---

## 2. 方案与关键决策

任务描述属于 `XxlJobInfo`，调度日志实体 `XxlJobLog` 本身没有该字段，需在日志分页查询里 JOIN `xxl_job_info` 带出。

**关键决策：**

- **LEFT JOIN（非 INNER）**：`xxl_job_log.job_id = xxl_job_info.id`。任务被删除后日志行仍应显示（描述留空）；INNER JOIN 会悄悄丢掉这些日志行。本 mapper 的 `findLostJobIds` 也用 LEFT JOIN，风格一致。
- **不动共用的 `Base_Column_List`**：它被 `pageList` 与 `load` 共用，而 `load` 无 JOIN。把 `job_desc` 塞进去会让 `load` 报「未知列」。只在 `pageList` 的 SELECT 里单独追加 `i.job_desc`。
- **`pageListCount` 不改**：仍是 `SELECT count(1) FROM xxl_job_log`，JOIN 对计数无意义。
- **DataTables 列按位置绑定 `<th>` 顺序**：FTL 表头与 JS `columns` 必须在「任务ID 之后、jobGroup 之前」同一位置插入新列，否则整行错位。
- **复用 i18n `jobinfo_field_jobdesc`**（三个语言文件均已存在），不新增 key。
- **原样展示**（不加 render 回调），与任务管理页一致。

---

## 3. 代码改动（4 文件，均在 `xxl-job-admin` 模块）

### 3.1 `core/model/XxlJobLog.java`
新增字段 + getter/setter：

```java
// job info
private int jobGroup;
private int jobId;
private String jobDesc;   // 任务描述，来自 xxl_job_info.job_desc（pageList LEFT JOIN 带出，非本表列）

public String getJobDesc() { return jobDesc; }
public void setJobDesc(String jobDesc) { this.jobDesc = jobDesc; }
```

### 3.2 `resources/mybatis-mapper/XxlJobLogMapper.xml`

resultMap 增加映射（`job_id` 映射后）：

```xml
<result column="job_id" property="jobId" />
<result column="job_desc" property="jobDesc" />
```

`pageList` 改 FROM + 追加列（WHERE/ORDER/LIMIT 不动）：

```xml
<select id="pageList" resultMap="XxlJobLog">
    SELECT <include refid="Base_Column_List" />, i.job_desc
    FROM xxl_job_log AS t
        LEFT JOIN xxl_job_info AS i ON t.job_id = i.id
    <trim prefix="WHERE" prefixOverrides="AND | OR" >
        ...（原条件不变）
    </trim>
    ORDER BY t.trigger_time DESC
    LIMIT #{offset}, #{pagesize}
</select>
```

### 3.3 `resources/templates/joblog/joblog.index.ftl`
任务ID 的 `<th>` 后、jobGroup 前，插入：

```ftl
<th name="jobId" >${I18n.jobinfo_field_id}</th>
<th name="jobDesc" >${I18n.jobinfo_field_jobdesc}</th>
<th name="jobGroup" >jobGroup</th>
```

### 3.4 `resources/static/js/joblog.index.1.js`
jobId 列后、jobGroup 列前，插入一列：

```javascript
{ "data": 'jobDesc', "visible" : true, "width":'15%' },
```

> 不需改：DAO 接口 `XxlJobLogDao`（签名不变）、`JobLogController.pageList`（返回的 `List<XxlJobLog>` 自然多出 `jobDesc`）、i18n 文件。

---

## 4. 构建与验证

### 4.1 构建
本机 Maven 在 IntelliJ 自带目录，需带 `-s settings.xml`、低内存 `MAVEN_OPTS`、强制双 flag（`!release` + `-parameters`，见 CLAUDE.md 第 13 节）：

```bash
cd "E:/xxl-job3.1.1" && \
JAVA_HOME="E:/IntelliJ IDEA 2026.1.3/jbr" \
MAVEN_OPTS='-Xmx512m -XX:MaxMetaspaceSize=256m -XX:ReservedCodeCacheSize=64m -Xss512k -XX:CompressedClassSpaceSize=128m -XX:+UseSerialGC -Djava.io.tmpdir=E:/tmp' \
"E:/IntelliJ IDEA 2026.1.3/plugins/maven/lib/maven3/bin/mvn" \
  -s E:/run-xxl/settings.xml -B clean install -DskipTests \
  -pl xxl-job-core,xxl-job-admin -am \
  -P '!release' -Dmaven.compiler.fork=false -Dmaven.compiler.parameters=true
```

结果：**BUILD SUCCESS**（core 2.3s + admin 2.6s），产物 `xxl-job-admin/target/xxl-job-admin-3.1.1.jar`（45MB，Spring Boot 重打包）。

### 4.2 直接 JOIN 校验
直接拿 `pageList` 的 SQL 跑 DB，确认 `job_id=1 → job_desc=示例任务01` 返回正确。

### 4.3 API 级验证
启动 admin（8081），登录（`POST /xxl-job-admin/login` userName=admin&password=123456），插入一条临时 `job_id=1` 日志行后查 `/joblog/pageList`：

```json
{"recordsFiltered":1,"data":[{"id":3,"jobGroup":1,"jobId":1,"jobDesc":"示例任务01",...}],"recordsTotal":1}
```

`"jobDesc":"示例任务01"` 出现在 `jobId` 之后。验证后删除该测试行。

---

## 5. 端到端测试（执行器 + 触发 + UI）

构建并启动执行器 sample（`xxl-job-executor-sample-springboot`），注册到 admin，触发 job 1，验证真实日志回调。

| 环节 | 结果 | 证据 |
|---|---|---|
| 执行器启动 | ✅ | RPC 9999 + web 8082 |
| 注册到 group 1 | ✅ | `address_list = http://192.168.2.67:9999/` |
| 触发 job 1（demoJobHandler） | ✅ | `{"code":200}` |
| 执行完成 | ✅ | 日志 id=4，`trigger_code=200 handle_code=200` |
| API 含 jobDesc | ✅ | 行 id=4 含 `"jobDesc":"示例任务01"` |
| 页面 HTML 含列 | ✅ | `<th name="jobDesc" >任务描述</th>`，列序 `任务ID→任务描述→jobGroup` |

触发命令（带登录 cookie）：
```bash
curl -s -b cj.txt -X POST 'http://127.0.0.1:8081/xxl-job-admin/jobinfo/trigger' -d 'id=1&executorParam=test-desc-001&addressList='
```

---

## 6. 发现并修复的环境问题

### 6.1 `run-admin311.ps1` 指向旧 jar（已修复）
脚本里 jar 路径是 `E:\xxl-job7.2\...\xxl-job-admin-3.1.1.jar`（7.2 工作副本），不是本次改的 `E:\xxl-job3.1.1\...`。导致首次验证时跑的是旧 jar、没有 `jobDesc`。
**修复**：把脚本第 9 行路径改为 `E:\xxl-job3.1.1\xxl-job-admin\target\xxl-job-admin-3.1.1.jar`。

### 6.2 执行器 sample 三处默认配置与本机不符（运行时 env 覆盖）
sample 的 `application.properties` 默认值需用环境变量覆盖才能在本机正确注册：

| 配置 | 默认值（错） | 覆盖为 |
|---|---|---|
| `xxl.job.admin.addresses` | `http://127.0.0.1:8080/xxl-job-admin` | `XXL_JOB_ADMIN_ADDRESSES=http://127.0.0.1:8081/xxl-job-admin` |
| `xxl.job.executor.logpath` | `/data/applogs/...`（Linux） | `XXL_JOB_EXECUTOR_LOGPATH=E:/run-xxl/executor-logs` |
| `server.port`（执行器自带 web） | `8081`（**撞 admin**） | `SERVER_PORT=8082` |

> ⚠️ 执行器有**两个端口**：RPC `xxl.job.executor.port=9999`（注册用）和 web `server.port`。后者默认 8081 会与 admin 冲突，报 `Port 8081 was already in use` 直接退出。
> accessToken 两边都是 `default_token`（一致）；appname `xxl-job-executor-sample` → group 1。

---

## 7. Git 管理

- 当前分支 `feat/joblog-jobdesc-column`，提交 `b6dc2b76`：
  ```
  feat(joblog): 调度日志列表「任务ID」后新增「任务描述」列
  ```
- 改动仅 4 个源文件；仓库外的 `run-admin311.ps1` 不在 git 跟踪范围。
- **未 push**（本地）。推送需 fine-grained PAT（带 Contents RW + Workflows 权限）。

---

## 8. 运行说明（备忘）

- **admin**：`E:\run-xxl\run-admin311.ps1`（已修正路径）→ http://127.0.0.1:8081/xxl-job-admin ，admin/123456。
- **执行器**：用 §6.2 的 env 覆盖 + `-Xmx256m -XX:MaxMetaspaceSize=150m -Djava.io.tmpdir=E:/tmp` 启动
  `E:\xxl-job3.1.1\xxl-job-executor-samples\xxl-job-executor-sample-springboot\target\xxl-job-executor-sample-springboot-3.1.1.jar`。
  注册在 ~30–60s 内绑定到 `xxl_job_group.id=1.address_list`。
- **内存**：本机余量 ~0.5–1.3GB。admin+执行器+MySQL 同跑是正常负载；但**不要在它们都跑着时再起 Maven 构建**（会 OOM 连带杀掉 MySQL）。
- **日志持久化**：`xxl_job_log` 行在执行器停掉后仍保留 —— 可随时停执行器腾内存，调度日志页照样看（含任务描述列）。

---

## 9. 当前运行状态（截至文档生成时）

| 服务 | PID | 端口 | 说明 |
|---|---|---|---|
| admin（带新功能） | 24276 | 8081 | 正确 jar，调度日志页已有「任务描述」列 |
| 执行器 sample | 23236 | 9999 / 8082 | 已注册 group 1，job 1 可触发 |
| MySQL | 17936 | 3306 | DB `xxl_job_311`，含真实测试日志 id=4 |

- 打开 UI：http://127.0.0.1:8081/xxl-job-admin/toLogin
- 停执行器：`taskkill /F /PID 23236`
- 停 admin：`taskkill /F /PID 24276`
