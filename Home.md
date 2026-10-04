Welcome to the AkiYggdrasil wiki!
# AkiYggdrasil Usage Wiki

> A server-side mod that lets one Minecraft server support multiple Yggdrasil authentication sources at the same time.
> This wiki is aimed at server owners, with step-by-step instructions for installation, configuration, and troubleshooting.

## Table of Contents

- [1. What Is This?](#1-what-is-this)
- [2. Quick Start](#2-quick-start)
- [3. Configuration File Details](#3-configuration-file-details)
- [4. Common Configuration Scenarios](#4-common-configuration-scenarios)
- [5. How Players Log In](#5-how-players-log-in)
- [6. Verification and Testing](#6-verification-and-testing)
- [7. FAQ](#7-faq)
- [8. Upgrade and Uninstall](#8-upgrade-and-uninstall)

---

## 1. What Is This?

By default, a Minecraft server only recognizes **Mojang official** authentication (`online-mode=true`).
Skin sites commonly used by players in China (such as LittleSkin and self-hosted authlib-injector skin sites) use their own Yggdrasil protocol. Official servers do not recognize their sessions, so external-login players cannot join.

What AkiYggdrasil does:

- When a player logs in, it queries each authentication source in the configured **order**; whichever source recognizes the session lets the player through;
- Skin texture signature verification uses a **multi-public-key set** (Mojang public key + the `signaturePublickey` published by each skin site), so both official and third-party players can display their own skins normally;
- It is a server-side-only mod. Players **do not need to install anything**, and launchers can continue to use external login as usual.

Built-in three authentication sources (in order):

| Order | Name | Type | Description |
|---|---|---|---|
| 0 | `ShiyoAki` | API | https://l.shiyeaki.top/api/yggdrasil |
| 1 | `LittleSkin` | API | https://littleskin.cn/api/yggdrasil |
| 2 | `MojangOfficial` | OFFICIAL | Mojang official |

## 2. Quick Start

### 2.1 Requirements

- Server: **NeoForge 1.21.1** (Minecraft 1.21.1 + NeoForge 21.1.x)
- Also compatible with hybrid servers such as **Youer** (Paper/Purpur-based + NeoForge) (tested on Youer 1.21.1)
- Java: **JDK 21** is required to run the server

### 2.2 Installation

1. Put `akiyggdrasil-0.1.0.jar` into the server's `mods/` folder;
2. Start the server (the config file is generated automatically on first launch);
3. Open `config/akiyggdrasil.ini` to confirm the configuration is correct;
4. Restart the server (or just continue, because the default configuration is enough).

That's it. You **do not** need to modify `server.properties`; leave `online-mode` at its default value.

### 2.3 What Happens on First Launch

```
mods/akiyggdrasil-0.1.0.jar
└── On startup, Mixin redirects the server authentication service
    ├── Reads config/akiyggdrasil.ini (generates a default three-source config if it does not exist)
    ├── Fetches metadata from each API source (to obtain signature public keys)
    └── Player login → queries authentication sources in order
```

You can see log output similar to:

```
[AkiYggdrasil] Auth environments: [ShiyoAki(...), LittleSkin(...), MojangOfficial(...)]
[AkiYggdrasil] Fetched signature public key from LittleSkin
```

## 3. Configuration File Details

Config file path: `<server directory>/config/akiyggdrasil.ini`

> The generated file includes **bilingual Chinese/English comments**, with the purpose of each field written inline.
> This section explains each field in more detail.

### 3.1 File Structure

```ini
# ============================================================
#  AkiYggdrasil authentication sources  /  认证源配置
#  Each [section] below is an authentication source. When a player logs in,
#  the server queries them in ascending ordinal order until one source confirms
#  the player's session.
#  Restart the server after changes. Delete this file to restore the default config.
# ============================================================

[ShiyoAki]          # Authentication source name, unique identifier (source name, must be unique)
type = API          # OFFICIAL = Mojang official / API = authlib-injector-compatible skin site (e.g. LittleSkin) (source type)
apiRoot = https://l.shiyeaki.top/api/yggdrasil/   # API source root URL; session/service URLs are automatically derived as <apiRoot>/sessionserver and <apiRoot>/minecraftservices (required when type = API)
ordinal = 0         # Priority; lower number is tried first / priority, lower number is tried first

[LittleSkin]
type = API
apiRoot = https://littleskin.cn/api/yggdrasil/
ordinal = 1

[MojangOfficial]
type = OFFICIAL     # Official source: uses the Microsoft account already logged in through the launcher
ordinal = 2
```

### 3.2 Field Descriptions

| Field | Applicable Type | Required | Purpose |
|---|---|---|---|
| `[name]` | All | Yes | Unique identifier of the authentication source (section name). You can name it anything, but it must not be duplicated |
| `type` | All | Yes | `API` = authlib-injector-compatible skin site; `OFFICIAL` = Mojang official |
| `apiRoot` | `API` | Yes | Root URL of the skin site's Yggdrasil API, e.g. `https://littleskin.cn/api/yggdrasil` (trailing `/` optional) |
| `sessionHost` | `OFFICIAL` | Optional | Custom session validation host (default: Mojang official `sessionserver.mojang.com`) |
| `servicesHost` | `OFFICIAL` | Optional | Custom services host (default: Mojang official `api.mojang.com`) |
| `ordinal` | All | Yes | Polling priority; **lower number is tried first**; must be ≥ 0 |

### 3.3 How Fields Affect Behavior

- **`ordinal`**: During player `hasJoined` session validation, sources are polled in this order. The first source that recognizes the session lets the player through, and later sources are not queried. Asking third-party sources first and official last can let external-login players avoid interfering with official authentication.
- **`type = API`**: `apiRoot` determines everything; session/service URLs are derived automatically:
  - Session validation: `<apiRoot>/sessionserver/hasJoined`
  - Session join: `<apiRoot>/minecraftservices/join`
- **`type = OFFICIAL`**: `apiRoot` is not needed. If `sessionHost`/`servicesHost` are provided, they override the default Mojang addresses (generally used for migration/proxy scenarios).

### 3.4 Syntax Rules

- Each line is `key = value`; spaces around `=` are optional;
- Lines starting with `#` or `;` are comments; trailing `#` is also a comment; both are ignored;
- Do not use spaces or special symbols in section names or key names;
- After changes, you **must restart the server** for them to take effect.

## 4. Common Configuration Scenarios

### Scenario 1: Only Open Your Own Skin Site + Official

```ini
[MySkin]
type = API
apiRoot = https://l.shiyeaki.top/api/yggdrasil/
ordinal = 0

[MojangOfficial]
type = OFFICIAL
ordinal = 1
```

### Scenario 2: Add a New Skin Site (Insert at the Front)

```ini
[NewSkin]
type = API
apiRoot = https://example.com/api/yggdrasil/
ordinal = 0          # Insert at the front

[ShiyoAki]
type = API
apiRoot = https://l.shiyeaki.top/api/yggdrasil/
ordinal = 1          # Move the existing one back

[LittleSkin]
type = API
apiRoot = https://littleskin.cn/api/yggdrasil/
ordinal = 2

[MojangOfficial]
type = OFFICIAL
ordinal = 3
```

### Scenario 3: Official-Only Server (This Mod Is Not Needed)

Delete the jar from `mods/`. This mod leaves no residue (it does not write world data or modify server.properties).

### Scenario 4: One Skin Site Is Down

Delete the corresponding `[section]` (or comment it out) and restart. If a source is unreachable, it only outputs a WARN log and is skipped; it will not crash the server or block login.

## 5. How Players Log In

Players **do not need to install anything**. In the launcher, choose "external login" (Yggdrasil):

### PCL (Plain Craft Launcher)

1. Settings → Launcher → Authentication Method → **Offline** (PCL's offline mode allows any username, but what actually takes effect is the "external login" below);
2. More accurate approach: PCL supports **authlib-injector parameters**. In "Settings → Version Isolation → Advanced Settings", enter:
   ```
   -javaagent:authlib-injector.jar=https://littleskin.cn/api/yggdrasil
   ```
   and place `authlib-injector.jar` in the same directory as the launcher;
3. Select the skin site to log in to, and enter the account and password.

### HMCL (Hello Minecraft! Launcher)

1. Launcher → Settings → **Accounts** → Add → **External Login (authlib-injector)**;
2. For the authentication server, enter the skin site address, e.g. `https://littleskin.cn/api/yggdrasil`;
3. Enter the account and password to log in.

> Key point: Whichever source the client uses to log in, the server queries the sources in order.
> As long as the client logs in with **any source present in the configuration**, it can join the server.
> Official players can log in normally with a Microsoft account.

## 6. Verification and Testing

### 6.1 Quickly Validate Authentication Sources Without Compiling

`tools/verify-auth.ps1` can check whether authentication sources are available without starting the server:

```powershell
# Only check metadata (signature public key, non_email_login, skinDomains)
.\tools\verify-auth.ps1

# Also use a test account to test the full flow: login → validate → logout
.\tools\verify-auth.ps1 -Username shiyo0218 -Password Aa123456

# Specify your own config file
.\tools\verify-auth.ps1 -ConfigPath .\config\akiyggdrasil.ini
```

### 6.2 Run Automated Tests

```powershell
.\gradlew.bat test                    # All tests (including online integration tests; requires internet)
.\gradlew.bat test --tests "*OfflineTest" --tests "*ConfigTest" --tests "*PublicKeyUtilTest"   # Only offline test cases
```

Online tests use the ShiyoAki test account by default (shiyo0218 / Aa123456); can be overridden with environment variables:

```
AKI_TEST_ROOT   # Default https://l.shiyeaki.top/api/yggdrasil
AKI_TEST_USER   # Default shiyo0218
AKI_TEST_PASS   # Default Aa123456
```

### 6.3 In-Game Verification

After joining, run `/list` or look at the player list: players from different authentication sources can be online at the same time. Players with skin sites display their own skins; official players display official skins.

## 7. FAQ

### Q1: External-login players get "Unable to verify login" / "Invalid session"

- Confirm that the skin site the player uses is **configured** in `akiyggdrasil.ini`;
- Confirm that `apiRoot` is an authlib-injector-compatible address (in the form `xxx/api/yggdrasil`), not the skin site homepage;
- Restart the server to make the configuration take effect;
- Use `verify-auth.ps1` to check whether that source is available.

### Q2: Skin Displays as Steve

- Third-party players' texture signatures are verified by the skin site's public key. Confirm that `Fetched signature public key from <source name>` appears in the server startup log;
- If a source does not publish `signaturePublickey`, that source's players' skins cannot have their signatures verified and will be rejected. A WARN will be logged. It is recommended to switch to a skin site that publishes a public key.

### Q3: Official Players Cannot Join

- Confirm that the `[MojangOfficial]` section exists and that its `ordinal` is last (or anywhere, really; only the official source recognizes official sessions);
- Confirm that the client is actually logged in with a Microsoft official account, not offline mode.

### Q4: Server Starts Slowly, with a Bunch of WARN Logs

- On startup, it fetches metadata from each API source in turn. If a source is unreachable, it waits for a timeout (WARN);
- Delete the unreachable source from the config to recover.

### Q5: Chat Signatures (PROFILE_KEY)

- Third-party Yggdrasil sources do not sign chat session keys. The mod uses "accept any signature" lenient validation for `PROFILE_KEY` (consistent with the reference implementation MultiYggdrasil), ensuring that players from all sources can **use chat**;
- Texture properties (skin/cape) are still **strictly verified** with real public keys.

### Q6: Will It Conflict with Other Authentication Mods?

- This mod redirects the server authentication service creation logic via Mixin. It may conflict with mods that also modify the `Main#main` authentication service. Do not use them together;
- It generally does not conflict with optimization or minigame mods.

### Q7: Can Cracked (Offline-Mode) Players Join?

- **No.** This mod only recognizes the authentication sources in the configuration. To allow cracked players, turn off `online-mode`, but that would remove all skin verification and contradict the mod's design goals.

## 8. Upgrade and Uninstall

- **Upgrade**: Stop the server → replace `mods/akiyggdrasil-0.1.0.jar` → start. Configurations are backward compatible.
- **Uninstall**: Stop the server → delete `mods/akiyggdrasil-0.1.0.jar`. You may also delete `config/akiyggdrasil.ini` (it does not affect world data).

---

## References

- Project [README](README.md)
- Auxiliary script documentation [tools/README.md](tools/README.md)
- Authentication source quick validation script `tools/verify-auth.ps1`

---

# AkiYggdrasil 使用 Wiki

> 一个让 Minecraft 服务器同时支持多个 Yggdrasil 认证源的服务端模组。
> 本 wiki 面向服主，手把手教你安装、配置和排错。

## 目录

- [1. 这是什么](#1-这是什么)
- [2. 快速开始](#2-快速开始)
- [3. 配置文件详解](#3-配置文件详解)
- [4. 常见配置场景](#4-常见配置场景)
- [5. 玩家如何登录](#5-玩家如何登录)
- [6. 验证与测试](#6-验证与测试)
- [7. 常见问题（FAQ）](#7-常见问题faq)
- [8. 升级与卸载](#8-升级与卸载)

---

## 1. 这是什么

默认情况下，Minecraft 服务器只认 **Mojang 正版**认证（`online-mode=true`）。
国内玩家常用的皮肤站（如 LittleSkin、自建 authlib-injector 皮肤站）使用自己
的 Yggdrasil 协议，正版服务器不认识它们的会话，外置登录玩家进不来。

AkiYggdrasil 做的事：

- 玩家登录时，按配置的**顺序**依次询问每个认证源，谁认识这个会话谁放行；
- 皮肤材质签名验证使用**多公钥集合**（Mojang 公钥 + 各皮肤站发布的
  `signaturePublickey`），所以正版和第三方玩家都能正常显示自己的皮肤；
- 纯服务端模组，玩家**什么都不用装**，启动器照常用外置登录。

内置三个认证源（按顺序）：

| 顺序 | 名称 | 类型 | 说明 |
|---|---|---|---|
| 0 | `ShiyoAki` | API | https://l.shiyeaki.top/api/yggdrasil |
| 1 | `LittleSkin` | API | https://littleskin.cn/api/yggdrasil |
| 2 | `MojangOfficial` | OFFICIAL | Mojang 正版 |

## 2. 快速开始

### 2.1 环境要求

- 服务端：**NeoForge 1.21.1**（Minecraft 1.21.1 + NeoForge 21.1.x）
- 也兼容 **Youer** 等 Paper/Purpur 系 + NeoForge 混合端（已在 Youer 1.21.1 上实测通过）
- Java：服务端运行需要 **JDK 21**

### 2.2 安装

1. 把 `akiyggdrasil-0.1.0.jar` 放进服务端的 `mods/` 文件夹；
2. 启动服务器（第一次启动会自动生成配置文件）；
3. 打开 `config/akiyggdrasil.ini` 确认配置无误；
4. 重启服务器（或直接继续，因为默认配置就够用）。

就这么简单。**不需要**修改 `server.properties`，`online-mode` 保持默认即可。

### 2.3 首次启动发生了什么

```
mods/akiyggdrasil-0.1.0.jar
└── 启动时 Mixin 重定向服务端认证服务
    ├── 读取 config/akiyggdrasil.ini（不存在则生成默认三源配置）
    ├── 抓取各 API 源的元数据（获取签名公钥）
    └── 玩家登录 → 按顺序轮询认证源
```

日志中可以看到类似输出：

```
[AkiYggdrasil] Auth environments: [ShiyoAki(...), LittleSkin(...), MojangOfficial(...)]
[AkiYggdrasil] Fetched signature public key from LittleSkin
```

## 3. 配置文件详解

配置文件路径：`<服务器目录>/config/akiyggdrasil.ini`

> 生成的文件自带**中英文双语注释**，每个字段的用途都写在行内。
> 本节把每个字段再详细解释一遍。

### 3.1 文件结构

```ini
# ============================================================
#  AkiYggdrasil authentication sources  /  认证源配置
#  下面的每个 [段] 都是一个认证源。玩家登录时，服务器按 ordinal 从小
#  到大依次询问，直到某个源确认了玩家的会话为止。
#  修改后重启服务器生效。删除本文件可恢复默认配置。
# ============================================================

[ShiyoAki]          # 认证源名称，唯一标识 (source name, must be unique)
type = API          # OFFICIAL = Mojang 正版 / API = authlib-injector 兼容皮肤站(如 LittleSkin) (source type)
apiRoot = https://l.shiyeaki.top/api/yggdrasil/   # API 源根地址，会话/服务地址自动推导为 <apiRoot>/sessionserver 与 <apiRoot>/minecraftservices (required when type = API)
ordinal = 0         # 优先级，数字越小越先尝试 / priority, lower number is tried first

[LittleSkin]
type = API
apiRoot = https://littleskin.cn/api/yggdrasil/
ordinal = 1

[MojangOfficial]
type = OFFICIAL     # 正版源：使用启动器已登录的微软账号
ordinal = 2
```

### 3.2 字段说明

| 字段 | 适用类型 | 是否必填 | 作用 |
|---|---|---|---|
| `[名称]` | 全部 | 必填 | 认证源唯一标识（段名），随意起名，但不能重复 |
| `type` | 全部 | 必填 | `API` = authlib-injector 兼容皮肤站；`OFFICIAL` = Mojang 正版 |
| `apiRoot` | `API` | 必填 | 皮肤站 Yggdrasil API 根地址，如 `https://littleskin.cn/api/yggdrasil`（结尾 `/` 可有可无） |
| `sessionHost` | `OFFICIAL` | 可选 | 自定义会话验证地址（默认 Mojang 官方 `sessionserver.mojang.com`） |
| `servicesHost` | `OFFICIAL` | 可选 | 自定义服务主机（默认 Mojang 官方 `api.mojang.com`） |
| `ordinal` | 全部 | 必填 | 轮询优先级，**数字越小越先尝试**，必须 ≥ 0 |

### 3.3 字段如何影响行为

- **`ordinal`**：玩家 `hasJoined` 会话验证时按此顺序轮询。第一个认识该会话
  的源直接放行，后面的源不再询问。**先问第三方源、最后问正版**的顺序可以
  让外置登录玩家不干扰正版验证。
- **`type = API`**：`apiRoot` 决定一切，会话/服务地址自动推导：
  - 会话验证：`<apiRoot>/sessionserver/hasJoined`
  - 会话加入：`<apiRoot>/minecraftservices/join`
- **`type = OFFICIAL`**：不需要 `apiRoot`。若填了 `sessionHost`/`servicesHost`
  则覆盖默认 Mojang 地址（一般是给迁移/代理场景用的）。

### 3.4 语法规则

- 每行 `键 = 值`，`=` 两边空格可有可无；
- `#` 或 `;` 开头是注释行，行尾 `#` 也是注释，都会被忽略；
- 段名、键名不要用空格和特殊符号；
- 修改后**必须重启服务器**才生效。

## 4. 常见配置场景

### 场景 1：只开放自己的皮肤站 + 正版

```ini
[MySkin]
type = API
apiRoot = https://l.shiyeaki.top/api/yggdrasil/
ordinal = 0

[MojangOfficial]
type = OFFICIAL
ordinal = 1
```

### 场景 2：增加一个新的皮肤站（插队到最前面）

```ini
[NewSkin]
type = API
apiRoot = https://example.com/api/yggdrasil/
ordinal = 0          # 插到最前

[ShiyoAki]
type = API
apiRoot = https://l.shiyeaki.top/api/yggdrasil/
ordinal = 1          # 原有的往后挪

[LittleSkin]
type = API
apiRoot = https://littleskin.cn/api/yggdrasil/
ordinal = 2

[MojangOfficial]
type = OFFICIAL
ordinal = 3
```

### 场景 3：纯正版服（不需要本模组）

把 jar 从 `mods/` 删掉即可。本模组没有任何残留（不写 world 数据、
不改 server.properties）。

### 场景 4：某个皮肤站挂了

直接删掉对应 `[段]`（或改成注释），重启即可。某源失联只会输出 WARN
日志、跳过该源，不会导致服务器崩溃或卡登录。

## 5. 玩家如何登录

玩家侧**无需安装任何东西**。启动器选择"外置登录"（Yggdrasil）即可：

### PCL（Plain Craft Launcher）

1. 设置 → 启动器 → 认证方式 → **离线**（PCL 的离线模式可以填任意用户名，
   但真正生效的是下方"外置登录"）；
2. 更准确的做法：PCL 支持 **authlib-injector 参数**。在"设置 → 版本隔离 →
   高级设置"中填入：
   ```
   -javaagent:authlib-injector.jar=https://littleskin.cn/api/yggdrasil
   ```
   并把 `authlib-injector.jar` 放到与启动器同级目录；
3. 选择要登录的皮肤站，输入账号密码。

### HMCL（Hello Minecraft! Launcher）

1. 启动器 → 设置 → **账户** → 添加 → **外置登录（authlib-injector）**；
2. 认证服务器填皮肤站地址，如 `https://littleskin.cn/api/yggdrasil`；
3. 输入账号密码登录。

> 关键点：客户端用哪个源登录，服务器就按顺序问哪个源。
> 客户端只要用**配置里有的**任意一个源登录，就能进服。
> 正版玩家用微软账号正常登录即可。

## 6. 验证与测试

### 6.1 不编译快速校验认证源

`tools/verify-auth.ps1` 可以在不启动服务器的情况下检查认证源是否可用：

```powershell
# 只检查元数据（签名公钥、non_email_login、skinDomains）
.\tools\verify-auth.ps1

# 顺便用测试账号实测 登录→校验→注销 全流程
.\tools\verify-auth.ps1 -Username shiyo0218 -Password Aa123456

# 指定自己的配置文件
.\tools\verify-auth.ps1 -ConfigPath .\config\akiyggdrasil.ini
```

### 6.2 跑自动化测试

```powershell
.\gradlew.bat test                    # 全部测试（含在线集成测试，需联网）
.\gradlew.bat test --tests "*OfflineTest" --tests "*ConfigTest" --tests "*PublicKeyUtilTest"   # 只跑离线用例
```

在线测试默认用 ShiyoAki 测试账号（shiyo0218 / Aa123456），可用环境变量覆盖：

```
AKI_TEST_ROOT   # 默认 https://l.shiyeaki.top/api/yggdrasil
AKI_TEST_USER   # 默认 shiyo0218
AKI_TEST_PASS   # 默认 Aa123456
```

### 6.3 游戏内验证

进服后执行 `/list` 或看玩家列表：来自不同认证源的玩家能同时在线。
有皮肤站的玩家显示自己的皮肤；正版玩家显示正版皮肤。

## 7. 常见问题（FAQ）

### Q1: 外置登录玩家提示 "无法验证登录" / "Invalid session"

- 确认该玩家用的皮肤站**已配置**在 `akiyggdrasil.ini` 里；
- 确认 `apiRoot` 填的是 authlib-injector 兼容地址（形如 `xxx/api/yggdrasil`），
  不是皮肤站首页；
- 重启服务器使配置生效；
- 用 `verify-auth.ps1` 检查该源是否可用。

### Q2: 皮肤显示为史蒂夫

- 第三方玩家的材质签名由皮肤站的公钥验证，确认服务器启动日志里
  `Fetched signature public key from <源名>` 出现；
- 若某源没发布 `signaturePublickey`，该源玩家的皮肤无法验证签名会被拒绝，
  日志会记录 WARN，建议换用发布公钥的皮肤站。

### Q3: 正版玩家进不来

- 确认 `[MojangOfficial]` 段存在且 `ordinal` 在最后（或任意位置都行，
  正版会话只有正版源认识）；
- 确认客户端用的确实是微软正版账号登录，而不是离线模式。

### Q4: 服务器启动很慢，日志一堆 WARN

- 启动时会依次抓取每个 API 源的元数据，某个源连不上就会等超时（WARN）；
- 把失联的源从配置里删掉即可恢复。

### Q5: 聊天签名（PROFILE_KEY）

- 第三方 Yggdrasil 源不签发聊天会话密钥，模组对 `PROFILE_KEY` 采用
  "接受任意签名"的宽松验证（与参考实现 MultiYggdrasil 一致），
  保证所有来源玩家的**聊天功能可用**；
- 材质属性（皮肤/披风）仍按真实公钥**严格验证**。

### Q6: 会与其它认证类模组冲突吗？

- 本模组通过 Mixin 重定向服务端认证服务创建逻辑，与同样改
  `Main#main` 认证服务的模组可能冲突，请勿同时使用；
- 与优化类、小游戏类模组一般无冲突。

### Q7: 盗版（离线模式）玩家能进吗？

- **不能。** 本模组只识别配置中的认证源。想要盗版进服请关闭
  `online-mode`，但那样会失去所有皮肤验证，与模组设计目标相悖。

## 8. 升级与卸载

- **升级**：停服 → 替换 `mods/akiyggdrasil-0.1.0.jar` → 启动。配置向后兼容。
- **卸载**：停服 → 删除 `mods/akiyggdrasil-0.1.0.jar`。可顺手删除
  `config/akiyggdrasil.ini`（不影响世界数据）。

---

## 参考

- 项目 [README](README.md)
- 辅助脚本说明 [tools/README.md](tools/README.md)
- 认证源快速校验脚本 `tools/verify-auth.ps1`