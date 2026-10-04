Welcome to the AkiYggdrasil wiki!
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