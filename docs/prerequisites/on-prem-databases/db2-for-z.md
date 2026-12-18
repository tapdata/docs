---
pdkId: db2z
---

# Db2 for z/OS

import Content from '../../reuse-content/_enterprise-features.md';

<Content />

Db2 for z/OS 是运行在 IBM Z 主机上的企业级关系型数据库。TapData 通过 IBM JCC（Type 4）驱动经 DDF 访问 Db2 for z/OS，实现表结构发现、全量数据同步与目标写入，并配合部署在 z/OS 上的 **Db2LogReader**（基于 Db2 IFCID 0306）捕获已提交的实时增量变更。

```mdx-code-block
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
```

## 支持版本与架构

| 类别 | 说明 |
| --- | --- |
| 版本 | IBM Db2 for z/OS 12、13 |
| 架构 | 无限制（实时增量暂不支持 Data Sharing） |

## 支持数据类型

| 类别 | Db2 数据类型 | 说明 |
| --- | --- | --- |
| 整数类型 | SMALLINT、INTEGER、BIGINT | - |
| 精确数值 | DECIMAL、NUMERIC | 目标端精度与小数位须不小于源端 |
| 浮点类型 | REAL、FLOAT、DOUBLE | 建议用边界值验证目标端转换 |
| 十进制浮点 | DECFLOAT | 仅支持全量读取，不支持 CDC 增量与目标写入 |
| 字符串与图形 | CHAR、VARCHAR、LONG VARCHAR、GRAPHIC、VARGRAPHIC、LONG VARGRAPHIC | 按列 CCSID 解码，中文列建议使用 CCSID `1208` |
| 二进制 | BINARY、VARBINARY、FOR BIT DATA | CCSID `65535` 按原始字节读写，不做字符转码 |
| 日期与时间 | DATE、TIME、TIMESTAMP、TIMESTAMP WITH TIME ZONE | 超过 9 位（10–12 位）小数秒暂不支持 CDC 增量解码 |
| 大对象（LOB） | CLOB、DBCLOB、BLOB | 全量单值上限 64 MiB；CDC 需开启**LOB 类型反查**且源表有主键，DELETE 与 UPDATE 旧值输出 `NULL` |
| 其他 | XML、ROWID | `XML` 仅支持全量读取（上限 64 MiB）；CDC 仅输出显式 `ROWID`，目标端不可显式写入 `GENERATED ALWAYS` 列 |

## 支持同步的操作

- **DML**：INSERT、UPDATE、DELETE
- **DDL**：
  - **源端采集**：新增列、修改列属性、删表（其他结构变更作为未知 DDL 按任务策略处理）
  - **目标应用**：建表、清表、删表（仅限当前账号拥有所有权的表）、建索引、新增列、修改列名、修改列属性（暂不支持自动应用需表空间 REORG 的删列 DDL）
- **视图**：仅支持全量读取，不支持增量同步（默认模型加载仅枚举基表，如需同步视图，请在连接**高级设置**的**包含表**中选择**自定义**并填写视图名称）

:::tip

- 作为目标库时，默认支持在插入冲突时转为更新（类似 UPSERT）；清空目标表固定使用 `DELETE FROM`，不会隐式执行 `TRUNCATE` 或 `DROP TABLE`。
- 源端 DDL 仅在事务提交后生效；即使任务设为“忽略 DDL”，源 JDBC 账号仍需具备 `SYSIBM.SYSOBDS` 查询权限以解码后续日志。

:::

## 功能限制与注意事项

- 仅支持同步关系型表与视图，不支持直接读取 z/OS 顺序数据集、PDS/PDSE、VSAM、IMS 或 CICS 数据。
- TapData 运行节点需同时连通 Db2 DDF 端口（元数据、全量与目标写入）及 z/OS 上的 Db2LogReader 监听地址（实时增量），两端网络与权限需分别准备和验证。
- 连接器内置 IBM JCC 驱动，但须由您提供与已购 IBM Db2 Connect 授权匹配的 z/OS 客户端激活许可证 JAR；Fix Pack 附带的许可证可能仅有 90 天试用期，不适用于长期生产运行。
- 实时 CDC 仅支持读取单成员 Db2 的活动日志，不承诺扫描归档日志。指定历史时间启动时，目标起点须在当前可读活动日志范围内；实际起点可能略早于指定时间并产生少量重放，目标端建议采用主键更新等幂等写入策略。
- IFCID 0306 日志记录仅包含 LOB 引用，不包含实际大对象字节。开启**LOB 类型反查**后，连接器会在源事务提交后、向下游交付事件前按主键从源基表补读当前值（若期间发生二次更新可能读到较新值）；未开启反查而日志出现 LOB 引用时，任务将报错并保留位点，不会静默丢弃数据。
- 字符数据按列级 CCSID 解码，中文场景建议优先使用 CCSID `1208`。连接配置中的**时区**仅影响时间字段语义转换，不会校准主机时钟；如增量延迟持续偏差，请参考[时钟同步排查](../../case-practices/best-practice/db2-for-z-log-reader.md#增量延迟持续偏差时钟同步检查)。

## 准备工作

在连接 Db2 for z/OS 前，请完成 JCC 许可证准备与 Db2 账号授权；如需实时增量同步，还需在 z/OS 主机部署 [Db2LogReader](../../case-practices/best-practice/db2-for-z-log-reader.md)。

### 准备 JCC 客户端许可证

请从已授权的 IBM Db2 Connect 激活包或安装介质中获取兼容的 z/OS 许可证 JAR（如 `db2jcc_license_cisuz.jar`）。Db2 Connect 12.1 及更高版本可能使用不同的许可证文件名，不能仅凭文件名判断许可证是否有效。上传后连接器会在实例级自动暂存许可证并在实例停止时清理，无需在运行环境中手动配置全局 `CLASSPATH`。

如已在 z/OS 主机安装 Db2LogReader，也可直接运行 `./ifi-reader jcc` 从本地 Db2 安装目录查找、校验并复制该许可证文件，详见[常用管理命令](../../case-practices/best-practice/db2-for-z-log-reader.md#常用管理命令)。

### 作为源库

1. 向 Db2 管理员确认 DDF 服务已启动，并获取 **DDF 地址**、**DDF 端口**、**Db2 位置名（DDF Location）**（区别于 SSID 或普通 Database 名，连接后可通过 `SELECT CURRENT SERVER FROM SYSIBM.SYSDUMMY1` 核对）及**表所属 Schema（Creator）**。

2. 为 JDBC 连接账号授予 DDF 访问权限、所选 JCC Package Collection（默认 `NULLID`）的执行权限，并按同步方式授予最小化表与目录权限（请替换 `<SCHEMA>`、`<TABLE>`、`<JDBC_AUTHID>` 为实际值）：

   ```mdx-code-block
   <Tabs className="unique-tabs">
   <TabItem value="全量数据同步" default>
   ```

   ```sql
   -- 授予系统目录查询权限（用于发现表、列、索引及待生效 DDL 状态）
   GRANT SELECT ON TABLE SYSIBM.SYSTABLES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSCOLUMNS TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSDATATYPES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSINDEXES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSKEYS TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSPENDINGDDL TO <JDBC_AUTHID>;

   -- 授予源表读取权限
   GRANT SELECT ON TABLE <SCHEMA>.<TABLE> TO <JDBC_AUTHID>;
   ```

   </TabItem>
   <TabItem value="增量数据同步">

   在完成**全量数据同步**所需权限的基础上，继续完成以下配置：

   1. 为待同步的源表开启 `DATA CAPTURE CHANGES`（DCC）：

      ```sql
      ALTER TABLE <SCHEMA>.<TABLE> DATA CAPTURE CHANGES;
      ```

      :::tip

      如希望由 TapData 在启动增量任务时自动开启 `DATA CAPTURE CHANGES`，需为 JDBC 账号额外授予源表 `ALTER` 权限并保持源节点的**自动启用表 CDC**开关开启；若生产环境要求变更须经 DBA 审批，请由 DBA 预先执行上述语句，并在任务源节点关闭该开关。

      :::

   2. 为 JDBC 账号补充增量元数据与历史表结构查询权限：

      ```sql
      -- 增量启动阶段查询表空间物理标识
      GRANT SELECT ON TABLE SYSIBM.SYSTABLESPACE TO <JDBC_AUTHID>;

      -- 如源表发生过或可能发生表结构变更，需查询历史行描述信息
      GRANT SELECT ON TABLE SYSIBM.SYSOBDS TO <JDBC_AUTHID>;
      ```

   3. 在 z/OS 主机部署并启动 **Db2LogReader**。JDBC 连接账号（`<JDBC_AUTHID>`）与 Db2LogReader Worker 运行身份（`ZOS_USER` / `<READER_AUTHID>`）是两套独立的权限主体，请由 Db2 管理员单独为 Reader 运行身份授予站点所需的 IFI 权限（含 `MONITOR2`、IFI Plan 执行权限及 Db2 模块库访问权限）：

      ```sql
      -- 为 Db2LogReader Worker 运行身份授予 IFI 读取权限（区别于 JDBC 连接账号）
      GRANT MONITOR2 TO <READER_AUTHID>;
      ```

      完整的部署与验证步骤请参见[部署 Db2 for z/OS 日志读取服务](../../case-practices/best-practice/db2-for-z-log-reader.md)。

   </TabItem>
   </Tabs>

### 作为目标库

1. 向 Db2 管理员确认目标库的 **DDF 地址**、**DDF 端口**、**Db2 位置名（DDF Location）** 及目标 **表所属 Schema（Creator）**，并确保目标 JDBC 账号具备 DDF 访问权限与所选 JCC Package Collection（默认 `NULLID`）的执行权限。

2. 按任务实际需要，为目标 JDBC 账号授予系统目录查询、表写入及对象管理权限（请替换 `<SCHEMA>`、`<TABLE>`、`<TARGET_DATABASE>`、`<TABLESPACE>`、`<JDBC_AUTHID>` 为实际值）：

   ```sql
   -- 授予系统目录查询权限（用于加载目标表结构及写入前的物理模型校验）
   GRANT SELECT ON TABLE SYSIBM.SYSTABLES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSCOLUMNS TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSDATATYPES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSINDEXES TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSKEYS TO <JDBC_AUTHID>;
   GRANT SELECT ON TABLE SYSIBM.SYSPENDINGDDL TO <JDBC_AUTHID>;

   -- 目标表写入权限（UPDATE/DELETE 的条件列同时需要 SELECT 权限）
   GRANT INSERT, UPDATE, DELETE, SELECT ON TABLE <SCHEMA>.<TABLE> TO <JDBC_AUTHID>;

   -- 如需由 TapData 自动建表，授予目标 Database 的建表与建表空间权限
   -- 若连接配置中 Database 留空并走 Db2 隐式存储，请由 DBA 评估默认 Database（如 DSNDB04）授权
   -- 注意：连接器会生成显式限定的 CREATE TABLE "<SCHEMA>"."<TABLE>"；
   -- 若目标 <SCHEMA> 与 <JDBC_AUTHID> 不同名，按 Db2 for z/OS 授权规则，除 CREATETAB 外还需匹配授权 ID/角色或目标库 DBADM/DBCTRL 等更高权限，请由 DBA 确认
   GRANT CREATETAB, CREATETS ON DATABASE <TARGET_DATABASE> TO <JDBC_AUTHID>;

   -- 如在连接配置中显式指定了默认 Table Space 或 LOB Table Space，还需授予对应表空间的 USE 权限
   GRANT USE OF TABLESPACE <TARGET_DATABASE>.<TABLESPACE> TO <JDBC_AUTHID>;

   -- 如需创建普通索引或唯一索引（主键随表创建，无需此项；如以角色或隐式限定方式建索引，可能另需 Schema 级 CREATEIN 权限）
   GRANT INDEX ON TABLE <SCHEMA>.<TABLE> TO <JDBC_AUTHID>;

   -- 如需应用新增列、改名或改属性等字段 DDL 变更，按需授予表级 ALTER 权限
   -- 说明：目标端自动删表（DROP TABLE）要求当前账号拥有表所有权或 DBA 批准的更高权限；
   -- 当前不支持自动应用涉及 REORG 物化维护的删列（DROP COLUMN），请由 DBA 手动规划执行
   GRANT ALTER ON TABLE <SCHEMA>.<TABLE> TO <JDBC_AUTHID>;
   ```

### 启用 TLS/SSL 连接（可选）

若 Db2 DDF 要求使用 TLS/SSL 加密通信，请提前向安全管理员获取 Db2 服务端证书或 CA 证书（PEM 格式），在创建连接时开启**使用 SSL**并上传 **SSL 证书 (PEM)**，同时填写 **SSL 证书密码**（用于保护连接器生成的 Java 信任库）。

## 连接 Db2 for z/OS

1. [登录 TapData 平台](../../user-guide/log-in.md)。
2. 在左侧导航栏，单击**连接管理**。
3. 单击页面右侧的**创建连接**。
4. 在弹出的对话框中，搜索并选择 **Db2 for Z**。
5. 根据下述说明填写连接信息：

   <img src={require('../../images/db2_for_z_connection.png').default} alt="Db2 for z/OS 连接示例" width="440" />

   - **连接信息设置**
     - **连接名称**：填写具有业务意义的独有名称。
     - **连接类型**：支持将 Db2 for z/OS 作为**源和目标**、**源头**或**目标**。
     - **DDF 地址**：Db2 DDF 主机名或 IP 地址，需确保 TapData 运行节点网络可达。
     - **DDF 端口**：Db2 DDF TCP 端口，默认为 `446`。
     - **Db2 位置名（DDF Location）**：填写 Db2 子系统的 DDF Location（非 `DB2_SSID`、Schema 或普通 Database 名称）。
     - **表所属 Schema（Creator）**：填写源表或目标表的 Schema / Creator 名称。
     - **用户名**、**密码**：填写具备相应权限的 Db2 认证账号与密码（权限准备详见[作为源库](#作为源库)或[作为目标库](#作为目标库)）。
     - **在列表中选择CDC Reader**：默认开启。开启后按以下情况配置：
       - **CDC Reader**：需要实时增量同步时，从列表中选择与当前 Db2 Location 对应的已注册实例（需先完成 [Db2LogReader 部署](../../case-practices/best-practice/db2-for-z-log-reader.md)）；若仅用于全量读取或作为目标库，保持上方开关开启并将此项留空即可（请勿关闭开关，否则连接测试会尝试连接手动端口）。
       - **CDC Reader 端口**：仅在关闭**在列表中选择CDC Reader**改用手动模式时填写，默认为 `9443`。手动模式复用 **DDF 地址**，要求该地址与端口可路由至 Reader 监听端口，否则请改用自动注册。
       - **Reader Client ID** / **Reader Client Secret**：手动模式下成对填写，可通过 `./ifi-reader access-key` 获取（需先配置 `TM_ENDPOINTS` 启动一次 Manager，详见[在 TapData 中关联 Reader](../../case-practices/best-practice/db2-for-z-log-reader.md#在-tapdata-中关联-reader)）。
     - **JDBC/SQLJ 客户端许可证文件**：必填，上传 IBM Db2 for z/OS 激活许可证 JAR 文件，获取方式见[准备 JCC 客户端许可证](#准备-jcc-客户端许可证)。
     - **JDBC 包集合（Collection ID）**：可选，默认为 `NULLID`。仅当现场绑定了自定义 JDBC Package Collection 时修改。
     - **Database**：可选，默认为空。仅在作为目标库建表且 DBA 指定了物理 Database 时填写（非 DDF Location）；纯源端任务留空即可。

   - **高级设置**
     - **Db2 连接建立超时（秒）**：建立 Db2 连接的最长等待时间，默认为 `30` 秒。
     - **等待 Db2 返回数据的最长时间（秒）**：建连后等待 Db2 返回数据的超时上限，默认为 `300` 秒（`0` 表示不限制）。
     - **附加连接参数**：附加 JDBC 参数，默认为 `useUnicode=yes&characterEncoding=UTF-8`，支持 `useUnicode`、`characterEncoding` 和 `socksNonProxyHosts`，多个参数以 `&` 分隔。使用 JVM SOCKS 代理时，可按主机名或通配域名排除（如 `socksNonProxyHosts=主机名|*.域名`，不支持 CIDR）。
     - **默认 Table Space**：可选，默认为空。仅在作为目标库自动建表时使用，填写前须先指定 **Database** 并确保表空间已存在且已授权。
     - **LOB Table Space**：可选，默认为空。仅在目标库需要显式指定 LOB 辅助表空间时填写，同样须配合 **Database** 使用（XML 存储由 Db2 自动管理，无需配置）。
     - **使用 SSL**：默认关闭。若 DDF 要求 TLS/SSL，请开启并上传 **SSL 证书 (PEM)** 及填写 **SSL 证书密码**，详见[启用 TLS/SSL 连接](#启用-tlsssl-连接可选)。
     - **时区**：默认为空（不做时区处理，保留源端无时区日期/时间字段的原始墙钟语义）。如需转换，请选择明确时区；启用后连接器启动时会读取 Db2 当前会话时区进行换算（若无法读取或解析会话时区，任务将在启动阶段报错）。
     - **使用共享挖掘**：[挖掘源库](../../user-guide/advanced-settings/share-mining.md)的增量日志，可为多个任务共享同一源库的增量日志采集进程，避免重复读取以降低源库负载；开启后需选择一个外存用于存储增量日志信息。
     - **包含表**：默认为**全部**（默认仅加载基表）；也可选择**自定义**并填写需要包含的表或视图名称，多个名称之间用英文逗号（`,`）分隔。
     - **排除表**：开启后可设定需要排除的表，多个表名之间用英文逗号（`,`）分隔。
     - **Agent 设置**：默认为**平台自动分配**，也可手动指定运行该连接的 Agent。
     - **模型加载时间**：当数据源中的模型数量少于 10,000 个时，每小时自动刷新一次；超过 10,000 个时，将在您指定的时间每天刷新一次。
     - **开启心跳表**：当连接类型为**源和目标**或**源头**时可开启。TapData 会在源库创建并定期更新 `_tapdata_heartbeat_table` 用于监测连接与任务健康状态（需源库 JDBC 账号具备相应的建表与写入权限；仅授予只读权限的源库请保持关闭）。心跳任务会在该数据源被同步任务引用并启动后自动运行。

6. 单击**连接测试**，测试通过后单击**保存**。

   :::tip

   连接测试会依次校验 JCC 许可证、DDF 建连、`SYSIBM.SYSDUMMY1` 健康查询以及（已配置时）CDC Reader 连通性。测试通过后，建议再执行一次 Schema 发现，并用小范围测试表验证全量读取、实时增量与目标写入。

   :::

## 节点高级特性

在配置数据同步或数据转换任务时，将 Db2 for z/OS 作为源节点时，您可以按需在节点的**高级设置** > **数据源专属配置**中调整以下参数：

![Db2 for z/OS 节点高级设置](../../images/db2_for_z_node_advanced_settings.png)

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| **SQL 执行超时（秒）** | `0` | 限制读取数据、统计行数或读取表结构等受控 SQL 的最长执行秒数，`0` 表示不限制。该参数不是网络 Socket 超时，也不覆盖所有 SQL（建连与网络读取等待超时请在连接**高级设置**中调整）。 |
| **自动启用表 CDC** | 开启 | 开启后，任务启动增量前会自动为源表执行 `DATA CAPTURE CHANGES`（需 JDBC 账号具备表级 `ALTER` 权限）。若由 DBA 预先开启，请关闭此开关。 |
| **等待 CDC 日志数据的最长时间（秒）** | `30` | 单次增量日志读取等待数据返回的最长时间。业务低峰期如频繁出现读取等待超时，可结合网络时延与任务 SLA 适当调大。 |
| **LOB 类型反查** | 关闭 | 开启后，连接器会在源事务提交后、向下游交付事件前按批次根据主键从源基表补读 INSERT/UPDATE 后的 LOB 当前值（要求源表有主键，且会增加源库查询负载）。 |

## 常见问题

- 问：连接测试或任务报错 `-4230` 或 SQLSTATE `42968` 怎么办？

  答：通常表示 JCC 客户端许可证缺失、无效、过期，或与 Db2 for z/OS 驱动版本不匹配。请联系授权管理员核对并更换有效的 z/OS 激活许可证 JAR（修改密码或网络配置无法解决此类错误）。

- 问：无法连接 DDF，应该从哪些方向排查？

  答：请由 Db2 管理员依次核对 DDF 服务状态、主机与端口、防火墙路由、DDF Location（可通过 `SELECT CURRENT SERVER FROM SYSIBM.SYSDUMMY1` 核对）、账号密码以及所选 JCC Package Collection 的执行权限。

- 问：连接测试通过，但 Schema 表发现失败？

  答：请核对 **表所属 Schema（Creator）** 拼写（Db2 未加引号对象默认为大写），以及 JDBC 账号是否已获得 `SYSIBM` 系统目录表的 `SELECT` 权限，详见[作为源库](#作为源库)。

- 问：创建连接时，CDC Reader 列表为空怎么办？

  答：请确认 z/OS 端 Db2LogReader 已启动、能正常访问 TapData Manager 且注册的源身份与 **Db2 位置名（DDF Location）** 匹配。可在 z/OS 安装目录运行 `./ifi-reader status` 与 `./ifi-reader list-members` 排查，详见[常见故障排查](../../case-practices/best-practice/db2-for-z-log-reader.md#常见故障排查)。

- 问：全量同步正常，但 CDC 无增量事件或启动失败？

  答：请依次确认源表已开启 `DATA CAPTURE CHANGES`（或 JDBC 账号具备 `ALTER` 权限且源节点已开启**自动启用表 CDC**）、源端确有已提交事务，以及 Db2LogReader 连通性与 `MONITOR2` 等 IFI 权限正常。

- 问：同步后中文字段出现乱码如何排查？

  答：字符数据按列级 CCSID 解码。请由 DBA 核对源列 CCSID（如 EBCDIC 37 与 UTF-8 1208）、`HEX(列)` 及独立 JCC 查询结果，确认源端历史写入编码无误；中文列建议优先使用 CCSID `1208`。

- 问：为什么 CDC 事件中的 LOB 字段为 `NULL` 或任务报错？

  答：IFCID 0306 日志不含实际大对象字节。DELETE 与 UPDATE 旧值中的 LOB 输出 `NULL` 属于能力边界；如需同步 INSERT/UPDATE 后的 LOB 当前值，请确保源表具备主键并在源节点开启**LOB 类型反查**。

## 相关文档

- [部署 Db2 for z/OS 日志读取服务](../../case-practices/best-practice/db2-for-z-log-reader.md)
