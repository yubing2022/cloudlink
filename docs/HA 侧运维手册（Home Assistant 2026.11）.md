# HA 侧运维手册（Home Assistant 2026.11）

> 面向 CloudLink HA 插件的部署、配置与排障。
> 本文**不含任何密钥、令牌、密码**；所有凭据都从部署环境现取。

## 0. 环境约定

| 项 | 值 |
|---|---|
| HA 主机 | `homeassistant.local`（局域网内 mDNS 名） |
| HA 版本 | 2026.11.0 |
| HA 发行版 | HA OS（Alpine），插件目录 `/config/custom_components/cloudlink/` |
| 插件部署方式 | 仓库 `ha-plugin/custom_components/cloudlink/` → 拷贝到上述目录 |
| 主机访问 | `ssh root@homeassistant.local`（密钥免密，见 §1） |

---

## 1. 进 HA 主机

```bash
ssh root@homeassistant.local
# 或 ssh root@<HA 的局域网 IP>
```

进的是 HA OS 的 `core_ssh` add-on shell。它是 **Alpine 精简环境**：

- 有 `/usr/bin/ha` CLI（`ha core info` / `ha core restart`）
- **没有 `python3`** —— 想跑脚本用 `ha` 或直接看文件
- **看不到 `/data/hassio`**（add-on 目录未挂载），所以查不了其它 add-on 的文件与日志
- Supervisor API 走 HA 代理（`/api/hassio/*`）需要 Supervisor 自己的鉴权，
  用户的 long-lived token 不通用

改完 Python 文件要**清 `__pycache__` 再重启**，否则旧字节码还在：

```bash
rm -rf /config/custom_components/cloudlink/__pycache__
ha core restart
```

---

## 2. HA 2026.11 的 API 与旧版不一样

### 2.1 配置流端点（旧路径全部失效）

| 用途 | 2026.11 正确写法 |
|---|---|
| 打开配置流（取表单） | `POST /api/config/config_entries/flow`，body `{"handler":"<domain>","show_advanced_options":false}` |
| 提交配置流 | `POST /api/config/config_entries/flow/{flow_id}`，body 是**顶层字段**（不是 `user_input` 包一层） |

返回 `{"type":"form","flow_id":"...","data_schema":[...]}`；
提交成功返回 `{"type":"create_entry","entry_id":"...","title":"..."}`。

**旧路径 `POST /api/config/config_entries/flow/init` 一律返回 404 `Invalid flow specified`**，
即使 handler 完全合法也如此 —— 这条报错极具误导性，会让人以为是集成名写错了。

### 2.2 WebSocket 命令（配置流不在 WS 里）

`/api/websocket` 可用且比 REST 更宽容（局域网直连被限流时走反向代理反而能通）。
配置条目相关命令：

| 命令 | 用途 |
|---|---|
| `config_entries/get` | 列出全部配置条目 |
| `config_entries/get_single` | 按 `entry_id` 取单个 |
| `config_entries/update` | 更新配置条目 |
| `config_entries/subscribe` | 订阅变更 |
| `config_entries/disable` | 禁用 |
| `config_entries/subentries/{list,update,delete}` | 子条目 |

**没有** `config_entries/flow/*` 之类的命令 —— 创建配置条目只能走 REST。

### 2.3 三个容易把人绕进去的现象

1. **REST 全部 500，但换新令牌后同一路径直接 200**
   旧令牌失效时 HA 2026.11 返回的是 **500**，不是 401。排查时容易误判成
   "反向代理坏了"，实际上换一个有效令牌就好了。

2. **认证端点对非受信 IP 返回 403**
   `/api/auth/providers`、`/api/auth/login_flow` 对非受信网段一律 403，
   所以**没法自己签发令牌**，必须由用户在 UI 里创建
   （用户资料 → 安全 → 长期访问令牌）。

3. **HA 有 IP 封禁**
   连续用失效凭据试几十次后，该 IP 会被封，后续所有请求返回 **403 Forbidden**
   （HA 的封禁响应就是这个）。走反向代理时封的是代理出口 IP，不受影响。

---

## 3. HACS 装不上集成：多半不是文件缺失

### 3.1 症状与误报

HACS 报：

```
Version v0.5.0 of <owner>/<repo> is missing the hacs.json file required for installation.
```

但 `hacs.json` **往往好好地存在于仓库根目录和对应 tag 里**。HACS 是在**取不到**
它的时候，把「网络失败」翻译成了「文件缺失」。

### 3.2 怎么区分「真缺失」和「取不到」

HACS 取 hacs.json 走的是 `raw.githubusercontent.com`。在受限网络里，诊断顺序：

```bash
# 1) 仓库里到底有没有？（contents API，ref 指定 tag）
curl -s "https://api.github.com/repos/<owner>/<repo>/contents/hacs.json?ref=<tag>" \
  | python3 -c "import sys,json,base64;print(base64.b64decode(json.load(sys.stdin)['content']).decode())"

# 2) 从 HA 主机上，这个域名通不通？（关键）
ssh root@homeassistant.local \
  'curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" \
   https://raw.githubusercontent.com/<owner>/<repo>/<tag>/hacs.json'

# 3) release 资产能不能下？（通常可以，因为走的是另一个 CDN）
ssh root@homeassistant.local \
  'curl -sL -o /tmp/x.zip -w "%{http_code} %{size_download}\n" \
   https://github.com/<owner>/<repo>/releases/download/<tag>/<asset>.zip'
```

如果第 1 步有、第 2 步不通、第 3 步通 —— 就是**元数据校验被网络卡住**，
按 §4 手动装即可，不必折腾 HACS。

### 3.3 受限网络下各 GitHub 域名的可用性（实测）

| 域名 | 用途 | 国内典型结果 |
|---|---|---|
| `raw.githubusercontent.com` | **只有它**：取 hacs.json 等原始文件 | **常被阻断** |
| `api.github.com` | REST API | 通 |
| `github.com` | 页面 / release 下载入口 | 通（慢） |
| `objects.githubusercontent.com` | release 资产的真实 CDN | 通 |
| `codeload.github.com` | 源码 tarball | 通 |

**所以「GitHub 装不了」通常只是 `raw.githubusercontent.com` 这一个域名不通**，
集成包本体往往能正常下载。

---

## 4. 手动安装集成（HACS 装不了时的标准流程）

release 资产在 `github.com` 上能直连，直接走 HACS 本来要用的那个 zip：

```bash
# 1) 下载（HA 主机上直接下，或在本地下再 scp 过去）
curl -sL -o x.zip https://github.com/<owner>/<repo>/releases/download/<tag>/<asset>.zip

# 2) 解到 custom_components/<domain>/
#    注意：zip 内部结构有两种，解之前先看
unzip -l x.zip | head
#    a) 扁平结构（文件直接在根）→ 直接解到目标目录
mkdir -p /config/custom_components/<domain>
unzip -oq x.zip -x "<asset>.zip" -d /config/custom_components/<domain>
#    b) 带一层 <domain>/ 或 custom_components/<domain>/ → 解压后再搬

# 3) 清缓存并重启
rm -rf /config/custom_components/<domain>/__pycache__
ha core restart
```

### 4.1 验证装好了（不用进 UI）

能开配置流就说明 manifest 有效、集成可加载：

```bash
# POST /api/config/config_entries/flow  {"handler":"<domain>"}
# → 200 且返回 step_id，即为加载成功
```

已装好的集成在 `GET /api/config` 的 `components` 里**未必出现**——
没有配置条目的集成不会被加载，属正常现象。

---

## 5. CloudLink 插件的部署与更新

### 5.1 首次安装

```bash
# 把仓库里的插件目录拷到 HA
scp -r ha-plugin/custom_components/cloudlink root@homeassistant.local:/config/custom_components/
ssh root@homeassistant.local \
  'rm -rf /config/custom_components/cloudlink/__pycache__ && ha core restart'
```

### 5.2 更新插件代码

```bash
# 逐文件比对，确认差异范围（避免整目录覆盖掉 HA 上的本地改动）
scp -r root@homeassistant.local:/config/custom_components/cloudlink/*.py /tmp/ha_installed/
for f in __init__.py cloud_client.py config_flow.py const.py manifest.json; do
  echo "$f: $(diff /tmp/ha_installed/$f ha-plugin/custom_components/cloudlink/$f | grep -c '^[<>]') 行差异"
done
```

差异应当只有预期内的那几行；确认后再覆盖 + 清缓存 + 重启。

### 5.3 插件的服务器地址改在哪

**运行时读的是配置条目里存的 `cloud_url`**（`entry.data["cloud_url"]`），
不是代码里的常量。所以：

- 换服务器 → **改 HA 里那条配置条目**（UI 的「重新配置」，或删除后重新添加）
- `const.py` 里的 `DEFAULT_CLOUD_URL` 只是**配置表单的默认值**，
  影响「以后重新添加集成时表单预填什么」，不影响运行
- 但仍建议把它同步成新地址，避免以后重新添加时填错

### 5.4 添加集成时需要的两个值

| 字段 | 来源 |
|---|---|
| Cloud server URL | 云端后端地址，形如 `http://<host>:<port>` |
| Cloud token | 云端注册 HA 实例时下发，**保存在部署环境里，不入库** |

> 云端 token 与 HA 的 long-lived token 是**两个不同的东西**：
> 前者给插件连云端用，后者给外部程序调 HA 的 API 用。

---

## 6. 排障速查

| 现象 | 先查什么 |
|---|---|
| HACS 说 hacs.json 缺失 | §3.2：多半是 `raw.githubusercontent.com` 不通，不是文件没了 |
| HA REST 全部 500 | 换有效令牌再试；旧令牌失效在 2026.11 上表现为 500 |
| HA 全部 403 Forbidden | 触发 IP 封禁；等封禁过期，或换出口 IP（走反向代理） |
| 配置流 404 `Invalid flow specified` | 用 §2.1 的新路径，不是 handler 写错 |
| 集成在「添加集成」里搜不到 | `/config/custom_components/<domain>/` 下得有 `manifest.json`；改完要清 `__pycache__` |
| 集成装了但 devices 里没有它 | 没配置条目就不会被加载，属正常 |
| `core_ssh` 里看不到某个 add-on | `/data/hassio` 未挂载到该 shell，改用 Supervisor API |
