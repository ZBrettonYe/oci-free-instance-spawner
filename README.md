# OCI Always Free 实例自动抢注（GitHub Actions 版）

在 OCI 创建 `VM.Standard.E2.1.Micro` 遇到 `Out of capacity / Out of host capacity` 时，用 GitHub Actions 定时重试，直到抢到容量为止。

核心脚本来自 [hitrov/oci-arm-host-capacity](https://github.com/hitrov/oci-arm-host-capacity)（MIT License），本仓库做了以下改造：

- 用 GitHub Actions 定时任务（每 10 分钟）+ 手动触发，替代本地 cron
- 私钥改为从 GitHub Secrets 注入，不落盘、不进仓库
- 创建实例时自动分配公网 IP（`assignPublicIp: true`）
- 固定为 Always Free 的 AMD 微实例配置：`VM.Standard.E2.1.Micro` / 1 OCPU / 1 GB

## 工作原理

1. 每次运行先调用 `ListInstances`，已有同规格实例数量达到 `OCI_MAX_INSTANCES` 就直接退出，不会重复创建。
2. 依次对可用域调用 `LaunchInstance`；某个 AD 报 `Out of host capacity` 时自动尝试下一个 AD。
3. 遇到 `Too many requests for the tenant`（429）时按 `TOO_MANY_REQUESTS_TIME_WAIT` 等待重试。
4. 创建成功后输出实例 JSON，之后的定时任务只做检查并退出。

## 部署步骤

### 1. 把本目录发布到 GitHub（Public 仓库）

- 方式 A（推荐）：GitHub Desktop → File → Add local repository → 选择本目录 → Publish repository → **取消勾选 Keep this code private**（Public 仓库的 Actions 分钟数不限；私有仓库每月 2000 分钟不够每 10 分钟跑一次）。
- 方式 B：在 GitHub 网页新建空仓库后，本地执行 `git remote add origin <url> && git push -u origin main`。

### 2. 生成 OCI API 密钥

OCI 控制台 → 右上角头像 → **My profile** → **API keys** → **Add API key** → 选 **Generate API key pair** → 下载私钥（`.pem`）→ 点 **Add**。

页面会显示配置预览，记下：

- `user` → `OCI_USER_ID`
- `tenancy` → `OCI_TENANCY_ID`
- `fingerprint` → `OCI_KEY_FINGERPRINT`
- `region` → 应为 `ap-mumbai-1`

### 3. 添加 Repository Secrets

仓库 → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**，逐个添加：

| Secret 名称 | 值 |
|---|---|
| `OCI_USER_ID` | API 密钥预览里的 `user` OCID |
| `OCI_TENANCY_ID` | API 密钥预览里的 `tenancy` OCID |
| `OCI_KEY_FINGERPRINT` | API 密钥预览里的 `fingerprint` |
| `OCI_PRIVATE_KEY` | 下载的 `.pem` 文件**完整内容**（含 `-----BEGIN PRIVATE KEY-----` 和 `-----END PRIVATE KEY-----` 两行） |
| `OCI_IMAGE_ID` | 系统镜像 OCID，见下一步 |
| `OCI_SSH_PUBLIC_KEY` | 你的 SSH 公钥（`ssh-ed25519 AAAA...` 一整行） |
| `OCI_AVAILABILITY_DOMAIN`（可选） | 可用域全名，如 `xxxx:AP-MUMBAI-1-AD-1`；不填则脚本自动遍历所有可用域 |

> 固定配置（区域、规格、子网 OCID、最大实例数等）已写在 `.github/workflows/launch.yml` 的 `env` 里，不需要放 Secrets。

### 4. 获取 OCI_IMAGE_ID（OCI Cloud Shell）

打开 OCI 控制台 → 右上角 **Cloud Shell** 图标（或 Developer Tools → Cloud Shell），执行：

```bash
oci compute image list --compartment-id <你的 tenancy OCID> \
  --operating-system "Oracle Linux" --shape VM.Standard.E2.1.Micro \
  --sort-by TIMECREATED --sort-order DESC \
  --query 'data[0:5].["display-name",id]' --output table
```

取第一行的 `id` 作为 `OCI_IMAGE_ID`。

顺手查可用域全名（填 `OCI_AVAILABILITY_DOMAIN` 用，可不填）：

```bash
oci iam availability-domain list --compartment-id <你的 tenancy OCID> --query 'data[].name'
```

### 5. 触发运行

仓库 → **Actions** → 左侧 **OCI Launch Retry** → **Run workflow**。

- 首次运行会安装 PHP 依赖，约 1 分钟。
- 日志里出现 `Out of host capacity` / `Out of capacity` 说明这次没抢到，等下一次定时任务即可。
- 出现实例 JSON（含 `"id": "ocid1.instance..."`）即创建成功；同时去 OCI 控制台 → Compute → Instances 确认实例状态为 RUNNING。

### 6. SSH 登录

实例创建时已分配公网 IP（可在实例详情页 → Attached VNICs → IPv4 Addresses 查看）：

```bash
ssh -i <你的私钥路径> opc@<公网IP>        # Oracle Linux 默认用户 opc
ssh -i <你的私钥路径> ubuntu@<公网IP>     # Ubuntu 默认用户 ubuntu
```

## 可调项（`.github/workflows/launch.yml`）

| 变量 | 默认 | 说明 |
|---|---|---|
| `cron` | `*/10 * * * *` | 重试频率；GitHub 定时任务最小间隔 5 分钟，且可能延迟 |
| `OCI_MAX_INSTANCES` | `1` | 最多保留几台同规格实例；Always Free 可改 `2` |
| `OCI_SUBNET_ID` | 已有的 ap-mumbai-1 子网 | 必须与实例同区域；换子网改这里 |
| `OCI_AVAILABILITY_DOMAIN` | 空 | 空 = 遍历所有 AD；填全名 = 只尝试该 AD（E2.1.Micro 需选 Always Free Eligible 的 AD，一般就是 AD-1） |

## 排错

| 日志现象 | 原因 / 处理 |
|---|---|
| `Out of host capacity` / `Out of capacity` | 正常，本次没抢到，等下一轮定时任务 |
| `Too many requests for the tenant` | 触发 OCI 限流，脚本会按 `TOO_MANY_REQUESTS_TIME_WAIT` 等待；也可把 cron 间隔调大 |
| `not eligible for Always Free` / `shape is not supported` 等非容量错误 | 当前尝试的 AD 不支持 E2.1.Micro，把 `OCI_AVAILABILITY_DOMAIN` 设为 Always Free Eligible 的 AD 全名（一般是 AD-1） |
| `Private key file does not exist` / `401 NotAuthenticated` | 检查 `OCI_PRIVATE_KEY` 是否为完整 PEM（含 BEGIN/END 行）、`OCI_KEY_FINGERPRINT` 是否匹配 |
| `Invalid ssh public key` | `OCI_SSH_PUBLIC_KEY` 必须是单行完整公钥，不能有换行 |
| `Cannot assign public IP` 类错误 | 子网是私有子网，换公有子网或把 `src/OciApi.php` 的 `assignPublicIp` 改回 `false` |

## 注意事项

- 私钥、SSH 私钥、`.env` 都不要提交进仓库；本仓库 `.gitignore` 已忽略 `vendor/`、`.env`、`*.pem`。
- 抢到实例后建议到 Actions 页面 **Disable workflow**，或直接删除 Secrets，避免定时任务空跑。
- 公共仓库如果 60 天没有任何提交/手动运行，GitHub 会自动停用定时任务；到 Actions 页面重新 Enable 即可。
- 不要同时在本地跑脚本或在控制台反复点击，容易触发 `Too many requests for the tenant`。
- 子网必须是公有子网，否则分配公网 IP 会失败。
- 脚本默认在根 Compartment 查询/创建实例；如果你的资源放在子 Compartment，需要自行调整 `index.php` 里的 compartmentId。

## License

MIT，基于 [hitrov/oci-arm-host-capacity](https://github.com/hitrov/oci-arm-host-capacity)。
