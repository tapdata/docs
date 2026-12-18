# 部署 Db2 for z/OS 日志读取服务

import Content from '../../reuse-content/_enterprise-features.md';

<Content />

**Db2LogReader** 是部署在目标 Db2 所在 **z/OS 主机**上的日志读取组件，通过 Db2 原生 IFI（IFCID 0306）接口读取活动日志，为 TapData 的 [Db2 for z/OS](../../prerequisites/on-prem-databases/db2-for-z.md) 连接器提供实时增量变更数据。本文先介绍从准备、安装到关联 TapData 数据源的完整上线步骤，随后提供日常运维、升级卸载与故障排查指南。

## 工作架构与组成

TapData 同步 Db2 for z/OS 时采用双链路协作：表发现、全量读取、目标写入与可选 LOB 反查通过 JDBC（DDF）直连 Db2；实时增量变更由运行在 z/OS 主机上的 Db2LogReader 读取后交付给 TapData 连接器。

![Db2LogReader 工作架构](../../images/db2_for_z_log_reader_architecture.png)

Db2LogReader 发布包包含以下核心组件：

| 组件 | 说明 |
| --- | --- |
| `DB2LOGR`（Manager） | 运行在 z/OS USS 中的常驻服务，负责向 TapData Manager 注册、上报状态与心跳，并管理日志读取作业、端口与恢复状态。 |
| `TAP306RD`（Worker） | 基于 IFCID 0306 的日志读取程序，以 JES 作业形式运行，由 Manager 按需提交、复用和停止，无需手工提交 JCL。 |
| `ifi-reader` | 统一的 USS 运维命令行入口，用于自动发现、部署、校验、启停、查看日志、APF 核验及提取 JCC 许可证。 |

## 使用限制与安全说明

- 面向单成员 Db2 for z/OS 12、13 的活动日志实时采集，暂不支持 Data Sharing 多成员架构，也不承诺扫描归档日志；表发现、全量读取、目标写入与可选 LOB 反查仍由 [Db2 for z/OS 连接器](../../prerequisites/on-prem-databases/db2-for-z.md)经 DDF/JDBC 执行。
- 同一 Db2 Location 下的多个 TapData CDC 任务会自动复用底层 Reader，各任务独立维护消费位点与表过滤，无需按表重复部署。
- 当前 Manager 原生监听及向 TapData Manager（TM）的注册上报均使用明文 HTTP（`http://`），`TM_ENDPOINTS` 中的 Bearer 认证凭据同样经该 HTTP 链路传输。切勿因示例端口为 `9443` 误认为已加密，也不可将配置改写为 `https://` 来启用 TLS；务必部署在受控内网、VPN 或防火墙隔离环境中。若站点安全规范强制要求仅允许 HTTPS，当前原生 HTTP 传输无法直接满足，请联系部署负责人评估受支持的安全接入方案。
- Reader 数据与管理接口默认启用 Bearer Token 认证，禁止匿名访问。Client ID、Client Secret 及签名密钥由 Manager 自动生成并持久化，相关服务身份与配置文件（如 `manager.env`）必须仅允许运行账号（`ZOS_USER`）读取，切勿放入共享目录或明文外发。

## 部署前准备

部署前请协同 **z/OS 管理员**、**Db2 管理员**与**网络 / TapData 管理员**核实以下条件：

| 准备项 | 协同角色 | 具体要求 |
| --- | --- | --- |
| z/OS 运行身份、工具与空间 | z/OS 管理员 | 1. 准备专用非特权账号 `ZOS_USER`（禁止使用 UID 0），具备专用 USS 安装及运行目录读写和执行权限，以及 JES 作业提交、查询与取消权限。<br/>2. 确认站点可用 ZOAU 工具：`opercmd`、`procwhence`、`dcat`、`dls`、`apfadm`（自动创建 Reader Load PDSE 另需 `dtouch`、`drm`）。<br/>3. 为独立安装与运行目录预留充足的 zFS 容量与用户配额，勿将安装目录指向用户 home 根目录。 |
| Reader 装载库与 APF | z/OS 管理员 | 为 `TAP306RD` 准备专用 Load PDSE（勿与 Db2 的 `SDSNLOAD` 混淆）并加入动态 APF 列表。部署流程会自动检查并在权限允许时尝试补加；若部署账号无 APF 管理权限，需由 z/OS 管理员协助授权。 |
| Db2 子系统与 IFI 权限 | Db2 管理员 | 1. 确认活动 `SSID`、`DDF Location`、IFI Plan 及启动库 `SDSNEXIT`/`SDSNLOAD`（单子系统环境可由安装器自动发现）。<br/>2. JDBC 连接账号与 Reader Worker 运行身份（`ZOS_USER`）为两套独立权限主体，需为 `ZOS_USER` 对应的 Db2 授权 ID 授予 `MONITOR2`（如 `GRANT MONITOR2 TO <READER_AUTHID>;`）、IFI Plan 执行权限以及 Db2 启动库访问权限。<br/>3. 未指定现有 Plan 时，安装器可在具备 JES 提交、Db2 BIND 和系统目录写权限的前提下按 `DB2_MANAGED_IFI_PLAN`（默认 `TAP306P`）自动创建；受限站点请由 DBA 预先绑定并在配置中指定 `DB2_IFI_PLAN`。 |
| 双向网络与端口 | 网络 / TapData 管理员 | 1. z/OS 主机可访问 `TM_ENDPOINTS`（`http://`）用于注册与上报心跳。<br/>2. TapData 连接器运行节点可访问 `ADVERTISE_IP:ADVERTISE_PORT`（`ADVERTISE_IP` 须为 z/OS 本机可绑定的网卡 IP）。 |

## 安装与启动

1. [联系 TapData 团队](../../appendix/support.md)获取适用于 z/OS 的 Db2LogReader 发布包，**上传至目标 Db2 所在的 z/OS 主机 USS 受控目录并解压**（例如 `/u/db2rdr/ifi306-package`，请勿上传到 TapData 服务器，也勿直接解压到用户 home 根目录或最终安装目录）。

   :::note 部署目录要求

   请在 z/OS USS 中指定独立的安装目录（例如 `/u/db2rdr/db2logreader-ifi0306`）并在下一步显式配置 `INSTALL_DIR`；**若留空，安装器会默认使用执行安装命令时的当前目录**。目录须使用绝对路径（建议仅含英文字母、数字、`_`、`-`），与发布包目录分开，确保部署及运行用户具备读写和执行权限及充足空间/配额，严禁使用用户 home 根目录或与其他应用共用，以免卸载时误删文件。

   :::

2. 在解压后的发布包根目录（包含 `package/` 目录）复制并编辑安装配置文件 `install.env`（采用纯文本 `KEY=VALUE` 格式，值两端不加引号、行尾不加注释；请勿写入密码、私钥、TM Token 或 Shell 命令，并确保文件仅对 `ZOS_USER` 可读）：

   ```ini
   # 以下均为示例占位值，请按现场实际环境替换（勿加引号，勿在行尾添加注释）
   ZOS_USER=DB2RDR
   ADVERTISE_IP=<zOS本机可绑定IP>
   ADVERTISE_PORT=9443
   TM_ENDPOINTS=http://<TapData_Manager地址>:8080
   INSTALL_DIR=/u/db2rdr/db2logreader-ifi0306

   # 以下 Db2 现场项留空时由安装器自动发现；存在多个候选或受限环境时请显式填写
   DB2_SSID=
   DB2_IFI_PLAN=
   DB2_SDSNEXIT=
   DB2_SDSNLOAD=
   ZOS_READER_LOAD_LIBRARY=
   ```

   常用配置项说明如下：

   | 参数 | 必填 / 默认值 | 说明 |
   | --- | --- | --- |
   | `ZOS_USER` | 必填 | 专用非特权 z/OS 运行账号。 |
   | `ADVERTISE_IP` | 必填 | Manager 本机绑定并向 TapData 公布的 IP 地址，须对 TapData 运行节点可达（不可填 `localhost` 或未配置在本机网卡的外部地址）。 |
   | `ADVERTISE_PORT` | 必填（示例 `9443`） | Manager HTTP 监听端口，请确保端口未被占用且防火墙已放行。 |
   | `TM_ENDPOINTS` | 自动注册或首次生成手动凭据时需配置 | TapData Manager 服务的 `http://` 地址与端口（例如 `http://<TapData_Manager地址>:8080`，无需包含其他访问路径）。同一 TM 集群的多节点可用大括号分组，例如 `{http://tm1:8080,http://tm2:8080}`；多组逻辑 TM 用逗号分隔。**即使计划采用手动关联模式，首次获取凭据前也须配置此项并启动一次 Manager**（详见[在 TapData 中关联 Reader](#在-tapdata-中关联-reader)）；留空且无预置凭据时将以离线方式运行，不自动生成凭据。 |
   | `AGENT_NAME` / `AGENT_ID` | 可选（默认自动生成） | 留空时由 Manager 自动生成实例名与 UUID。迁移或重装时应保留已有身份，切勿同时运行两个使用相同身份的 Manager 实例。 |
   | `INSTALL_DIR` | 强烈建议显式指定（留空默认当前目录） | 独立的专用安装目录，需满足上述**部署目录要求**。若留空，安装器将默认使用执行安装命令时的当前目录。 |
   | `ZOS_LOG_PATH` | 可选（默认安装目录） | 存放服务日志、状态与运行数据的 USS 绝对路径，需纳入空间监控。 |
   | `DB2_SSID` | 可留空自动发现 | 目标活动 Db2 子系统 ID（多子系统共存时建议显式指定）。 |
   | `DB2_IFI_PLAN` | 可留空 | 现场已授权的 IFI Plan 名称；留空时安装器优先探测并按需创建默认受管 Plan（`TAP306P`）。 |
   | `DB2_MANAGED_IFI_PLAN` | 可选（默认 `TAP306P`） | 仅在无现成 Plan 且 DBA 批准自动绑定自定义受管 Plan 名称时修改。 |
   | `DB2_SDSNEXIT` / `DB2_SDSNLOAD` | 可留空自动发现 | 目标活动 Db2 子系统的 MVS 启动装载库（非 USS 目录，也非 Reader Load 库）。 |
   | `ZOS_READER_LOAD_LIBRARY` | 可留空自动选择/创建 | 存放 `TAP306RD` 的专用 Load PDSE（留空时优先复用唯一包含 `TAP306RD` 的 `ZOS_USER.*` 库，无匹配时尝试创建 `<ZOS_USER>.TAP306.LOAD`；存在多个候选库时需管理员显式选择）。 |
   | `ZOS_WORKER_KIND` | 当前发布值 `JES` | 保持默认值 `JES`（由 Manager 调度 JES Worker 作业），切勿参考旧示例修改为 `USS`。 |

3. （可选）先执行自动发现，核对活动 Db2 子系统、启动库（`SDSNEXIT`/`SDSNLOAD`）、BSDS 数据集、DDF Location 及可用 IFI Plan：

   ```bash
   ./package/ifi-reader -f install.env discover
   ```

   :::tip

   `discover` 仅探测并回写缺失配置，不会执行安装或启动服务。若现场存在多个活动 Db2 子系统或候选库，命令会列出候选项供管理员确认。

   :::

4. 执行一键部署并启动服务：

   ```bash
   ./package/ifi-reader -f install.env deploy
   ```

   `deploy` 会依次完成现场发现、配置校验、准备 Reader Load PDSE、复制 `TAP306RD`、核验/补加动态 APF、生成运行配置与 JCL 模板，随后安装并启动 Manager。

5. 切换至安装目录，核验部署状态与日志：

   ```bash
   cd /u/db2rdr/db2logreader-ifi0306
   ./ifi-reader validate
   ./ifi-reader status
   ./ifi-reader logs --tail 200
   ```

   确认 `status` 显示 Manager 运行中、策略为 `IFCID_0306`、Worker 模式为 `JES`。请注意，`status` 显示运行中仅代表 Manager 进程在线，不等于 Worker 与 Db2 IFI 权限已验证通过；还需在关联数据源后，通过测试 CDC 任务与日志确认 JES Worker 可成功连接目标 Db2 / IFI Plan 读取日志，且 TapData 连接器能够通过认证访问 Reader。

   :::tip 关于动态 APF 持久性

   `deploy` 与 `install` 已内置动态 APF 检查与自动补加逻辑，正常部署成功后无需再手动执行 `./ifi-reader apf`。但安装器不会改写 z/OS 持久化 APF 配置（如 `PROGxx`），系统 IPL 后条目是否保留取决于站点 APF 策略；若 IPL 或装载库卷变更后提示 APF 失效，请由 z/OS 管理员运行 `./ifi-reader apf` 核验并补加。

   :::

## 在 TapData 中关联 Reader

完成上述部署后，即可返回 TapData 创建或编辑 [Db2 for z/OS](../../prerequisites/on-prem-databases/db2-for-z.md#连接-db2-for-zos) 数据源并关联 Reader：

- **自动发现（推荐）**：当 `TM_ENDPOINTS` 连通且注册成功后，Reader 会自动出现在 **CDC Reader** 列表中。请核对选中 Reader 对应的源身份与数据源配置中的 **Db2 位置名（DDF Location）** 一致。
- **手动关联**：若网络策略不允许自动注册，可在 z/OS 安装目录执行以下命令查看客户端凭据：

  ```bash
  ./ifi-reader access-key
  ```

  在 TapData 连接配置中关闭**在列表中选择CDC Reader**，填写与 `ADVERTISE_PORT` 一致的 **CDC Reader 端口**，并将输出的 `ClientId` 和 `ClientSecret` 成对填入 **Reader Client ID** / **Reader Client Secret**。使用手动模式时请注意：
  - **网络路由要求**：手动模式复用数据源配置中的 **DDF 地址**作为 Reader 主机地址，要求不仅与 Db2 共址，还须确保连接器实际访问的 **DDF 地址**和 **CDC Reader 端口**可路由至 Reader 监听端口。手动凭据不能替代网络连通性；若存在 VIP、多网卡或 NAT 转发限制，请改用自动发现模式。
  - **首次凭据生成前提**：首次运行 `access-key` 前，须先用包含 `TM_ENDPOINTS` 的配置启动一次 Manager 以生成并持久化凭据（即使启动时 TM 暂不可达，Manager 仍会生成凭据并在后台持续重试注册）。若配置未填写 `TM_ENDPOINTS` 且无预置凭据，Reader 将以离线模式运行且不生成凭据，`access-key` 会提示凭据不可用。

## 日常运维

### 常用管理命令

安装完成后，在专用安装目录通过 `./ifi-reader` 执行日常管理（首次安装或升级前在解压后的发布包根目录使用 `./package/ifi-reader -f install.env ...`）：

| 命令 | 说明 |
| --- | --- |
| `./ifi-reader -h` / `--help` | 查看当前支持的命令与选项格式（无独立 `help` 子命令）。 |
| `./package/ifi-reader -f install.env discover` | 探测活动 Db2 子系统、启动库、BSDS、DDF Location 及可用 IFI Plan 并回写配置，不执行安装或启动（安装完成后也可在安装目录运行 `./ifi-reader discover`）。 |
| `./package/ifi-reader -f install.env install` | 仅安装或升级程序文件与运行配置，不启动 Manager（替换运行中实例前请先受控停止服务）。 |
| `./package/ifi-reader -f install.env deploy` | 执行发现、校验、安装/升级、动态 APF 核验并启动 Manager（升级时会自动先停旧服务再启动）。 |
| `./ifi-reader status` | 查看 Manager 运行状态、PID、策略、Worker 模式及主要路径（运行中仅表示进程在线，不等同于 IFI 已验收）。 |
| `./ifi-reader validate` | 校验配置文件、安装文件及运行前置条件，适合重启前或排障时先执行。 |
| `./ifi-reader start` / `stop` / `restart` | 启动、有序停止或重启 Manager（停止时会妥善处理其调度的 JES Worker）。 |
| `./ifi-reader logs [--tail N] [--follow]` | 查看 Manager、Worker、状态及审计日志（默认各显示最近 80 行）。 |
| `./ifi-reader apf` | 核验并按需补加 Reader 专用 Load 库的动态 APF 条目（需系统管理权限）。 |
| `./ifi-reader jcc [-o <目录>]` | 从本机 Db2 安装目录（默认 `/usr/lpp/db2`，可通过 `DB2_JCC_INSTALL_ROOT` 指定）查找并验证与可读 `db2jcc4.jar` 同目录的许可证，复制生成 `db2jcc_license_cisuz.jar` 供连接器上传使用（默认输出到当前目录；`-o` 指定目录须已存在且可写）。 |
| `./ifi-reader access-key` | 查看当前 Reader 的 `ClientId` 与 `ClientSecret`（敏感凭据，请妥善保管；首次生成需先以含 `TM_ENDPOINTS` 的配置启动一次 Manager）。 |
| `./ifi-reader list-members` | 查看已配置的 TapData Manager 地址组及注册/连接状态。 |
| `./ifi-reader add-member [-accessCode <码>] [-publicKeyPath <PEM>] <TM URL...>` | 运行中动态添加 TapData Manager 地址组，通常无需重启；如管理员提供了接入码或公钥文件可按需附带对应选项，一次传入多个 URL 将归为同一逻辑 TM 集群。 |
| `./ifi-reader remove-member <TM URL...>` | 从配置中移除一个或多个已退役的 TapData Manager 地址。 |

常用全局与危险选项说明：

| 选项 | 适用命令 | 说明 |
| --- | --- | --- |
| `-f <文件>` / `--config <文件>` | 通用 | 指定配置文件路径。未指定时依次读取环境变量 `DB2LOGREADER_CONFIG`、命令同目录的 `agent.env`（首次执行发布包内 `discover`/`install`/`deploy` 时回退到 `install.env`）。 |
| `--timeout <秒>` | `add-member` / `remove-member` | 设置等待成员变更生效的超时时间，默认 `30` 秒。 |
| `--reset-raw` | `deploy` / `install` | **高危选项**：强制丢弃既有 IFCID 0306 raw 流而非续写，会破坏现有消费者依赖的历史数据。**切勿将其作为日常清理手段**，仅可在获批维护窗口、确认历史数据不再需要且已安全停止 Manager 与 Worker 后使用。 |

### 容量管理与代理配置

- **监控空间、配额与保留机制**：默认情况下运行目录位于 `ZOS_LOG_PATH`（默认同安装目录），raw 分段目录为 `$ZOS_LOG_PATH/r.d`（可通过 `ZOS_CDC_RAW_PATH` 自定义），capture 目录为 `$ZOS_LOG_PATH/captures`（可通过 `ZOS_CDC_CAPTURE_ROOT` 自定义）。定期检查实际目录所在文件系统的可用空间与用户配额：

  ```bash
  df -k /u/db2rdr/db2logreader-ifi0306
  du -sk /u/db2rdr/db2logreader-ifi0306 /u/db2rdr/db2logreader-ifi0306/r.d /u/db2rdr/db2logreader-ifi0306/captures
  ```

  关键默认容量策略如下：
  - **分段与自动预算**：raw 单段默认约 `64 MiB`；`ZOS_CDC_RAW_RETAIN_BYTES=0` 与 `ZOS_CDC_RAW_MAX_BYTES=0` **不表示无上限写盘**，默认自动按文件系统容量的约 `70%` 扣除保留区计算上限，并至少预留 `2` 个分段或文件系统容量的 `5%`（取较大值）作为安全 reserve；同时受 z/OS 用户配额约束。
  - **空间告警与保护**：默认清理策略为 `alert`（无法安全回收空间时上报告警，不会静默抛弃慢消费者的位点）。当空间低于 reserve 时，Reader 自动暂停新读取并保留位点；持续不足达到暂停上限（默认 `1800` 秒）后将以返回码 `40` 安全退出且不自动重启。**切勿直接删除 raw、运行状态或 checkpoint 文件来腾空间**，请先联系 z/OS 管理员扩容或迁移运行目录，再手动执行 `./ifi-reader start` 恢复服务。
- **代理与负载均衡**：若 TapData 与 Reader 之间经过代理或负载均衡器，请关闭对二进制流式响应（如 `application/vnd.tapdata.ifi0306.v2`、`application/octet-stream`）的 gzip 压缩与响应缓冲，并确保空闲超时大于心跳与回调间隔。

### 升级

1. 将新版本发布包上传至 z/OS 受控目录并解压，提前备份并核对以下关键信息与运行状态：
   - Manager 稳定实例身份（`AGENT_ID`/`AGENT_NAME`）及其生成的客户端凭据；
   - Db2 子系统（`DB2_SSID`）、IFI Plan、Db2 启动库（`SDSNEXIT`/`SDSNLOAD`）及 Reader APF 装载库；
   - 配置文件（`install.env`、`agent.env`、`manager.env`）、checkpoint、raw 流与 Manager state/audit 记录；
   - 升级前后的版本号、JES spool 及 Reader stdout/stderr。
2. 在解压后的发布包根目录（包含 `package/` 与 `install.env`）执行 `./package/ifi-reader -f install.env deploy` 完成升级。流程会自动先停止旧 Manager、替换程序并重启，同时保留既有运行身份、凭据与状态。
3. 切换至安装目录（`INSTALL_DIR`），运行 `./ifi-reader validate` 与 `./ifi-reader status`，并通过测试 CDC 任务验证握手、已提交事件交付与位点推进。

:::caution

切勿将旧实例的 checkpoint 或 raw 流跨源复用到另一个 Db2 源身份上，以免破坏日志连续性判断。

:::

### 卸载

使用发布包中的独立卸载脚本并显式指定专用安装目录（请将下方示例包路径与安装目录替换为现场实际路径）：

```bash
/u/db2rdr/ifi306-package/ifi-reader-uninstall.sh --install-dir /u/db2rdr/db2logreader-ifi0306
```

脚本会检测正在运行的 Manager 与 JES Worker，发现运行中实例时会提示交互确认；只有确认后才停止服务、取消 Reader 作业，并删除程序、JCL、raw 流、checkpoint、运行状态及临时文件（配置文件、普通日志、Reader stdout/stderr 与审计记录会保留）。若拒绝确认或在无法交互确认的非交互环境中执行，卸载将自动取消且不会删除任何文件。卸载前请务必备份需要留存的 raw/checkpoint 与运行状态，切勿在包含其他业务文件的目录中执行，也不要把卸载当作普通重启使用。

## 常见故障排查

### 增量延迟持续偏差（时钟同步检查）

若任务监控中的增量延迟长期固定偏大、偏小或出现异常值，并不一定意味着 Reader 积压，常见原因是 TapData 引擎主机与 z/OS / Db2 的时钟存在偏差。

1. 在同一时间窗口，分别在 TapData 引擎主机与 z/OS USS 执行以下命令，采样对比 UTC 时间（可重复 2–3 次判断是固定偏移还是持续漂移）：

   ```bash
   date -u '+%Y-%m-%dT%H:%M:%SZ'
   ```

2. 若怀疑 Db2 子系统时间与 USS 系统时间不一致，请 DBA 同时核对 Db2 的 `CURRENT TIMESTAMP` 与 `CURRENT TIMEZONE` 并换算为 UTC 比较。
3. 确认存在偏差后，请按企业统一时间同步策略检查并对齐 NTP/STP 等时间源，切勿通过修改连接器**时区**字段或手工调整位点来抵消时钟偏移。

### 高频异常速查

| 现象 / 信号 | 可能原因 | 排查与处理建议 |
| --- | --- | --- |
| `status` 显示 `stopped` | Manager 未启动，或配置、权限、文件编码检查未通过 | 先运行 `./ifi-reader validate` 与 `./ifi-reader logs --tail 200`，修复报错后再执行 `start`。 |
| Manager 运行中，但连接器无法连接 | 网络不通、防火墙拦截、认证凭据不匹配或 `ADVERTISE_IP` 不可达 | 核对 `ADVERTISE_IP:ADVERTISE_PORT`、TapData 到 z/OS 的路由与端口放行、`TM_ENDPOINTS` 及 Reader 凭据。 |
| Reader 作业快速退出或无法就绪 | JES/JCL 错误、Db2 装载库/APF 授权失效、IFI Plan 或 `MONITOR2` 权限不足 | 保留 JES Job ID、完整 JES spool 与 `./ifi-reader logs`，由 z/OS 与 Db2 管理员核对 APF 列表（可运行 `./ifi-reader apf`）及 IFI 授权。 |
| `RAW_WRITE_PAUSED`、`RAW_WRITE_ABANDONED`（返回码 `40`）或提示磁盘空间不足 | USS 安装目录、运行目录或用户配额低于 reserve，触发写入暂停或达到 1800 秒上限后安全退出 | 使用 `df -k` 与 `du -sk` 核实实际目录占用与用户配额，扩容或迁移运行目录；确认源端日志仍覆盖断点后手动 `start`（若日志已回收，需执行经批准的重新初始化）。**切勿删除 raw/checkpoint 文件**。 |
| `RETENTION_BLOCKED` 或 `RAW_PRUNE_FLOOR_STALE` | 存在慢消费者阻塞安全清理边界，或 Manager 发布的清理边界过期导致 Reader 暂停回收 | 按告警定位滞后任务并恢复消费（或扩容），若为边界过期则优先恢复 Manager 健康状态；切勿强行删文件或跳过慢消费者位点。 |
| `CAPABILITIES ... replay_floor=missing` | Reader 无法证明安全的历史/重放下界，部分恢复与安全回收能力未就绪 | 检查 BSDS 发现配置、时间锚点与 Db2 活动日志可读范围；切勿手工删除流文件或前移位点。 |
| 历史时间起点被拒绝或提示日志超出可读范围 | 请求起点早于当前活动日志可读范围（实时路径不承诺扫描归档日志） | 联系 DBA 核实活动日志覆盖范围，决定调整至可用位点启动，或重新执行全量初始化。 |
| TM 状态 `Offline` 或长时间未更新 | z/OS 到 TapData Manager 网络中断或地址配置错误 | 检查 `TM_ENDPOINTS`（确认使用 `http://`）、路由与防火墙，并运行 `./ifi-reader list-members` 与查看 Manager 日志；网络恢复后 Manager 会自动重试。 |
| 日志提示 `agent config line has no equals sign` | 配置文件格式或字符编码异常 | 确认配置文件严格采用 `KEY=VALUE` 格式且无非法换行或编码混用，修正后运行 `validate` 并重启。 |

:::tip

向 TapData 技术支持提交故障排查时，建议同步保留：TapData 任务/连接 ID、Db2 Location 与 SSID、`./ifi-reader status` 与日志输出、JES Job ID 及 spool、错误码和发生时间。对外提交日志前请务必脱敏密码、Reader Secret 等敏感信息。

:::
