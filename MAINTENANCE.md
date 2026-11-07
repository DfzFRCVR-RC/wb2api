# wb2api 维护手册（改造施工图）

> **用途**：让接手的 AI 快速认识本仓库，并能照着重新应用全部自研改造。
> **性质**：通用型项目认知 + 改造施工图。不绑定具体版本；跨大版本时才需重核基础功能。
> **使用方法**：新开对话时，把本文档 + 当前目标版本号一起发给 AI。

---

## 〇、给接手 AI 的开工说明

**本仓库不是纯上游代码。** 它基于上游版本，另加若干项自研改造，散落在 4 个文件里。

接手时按这个顺序做：

1. 先读第四章（升级 SOP），搞清楚哪些东西绝对不能丢
2. **先升级到纯上游版本并跑通**，确认服务正常再动手
3. 再按第五章逐项移植，**每移一项立刻验证**，不要一次改完再测
4. 第六章是踩过的坑，尤其 6.2 —— 照抄行号替换函数会删掉上游新增的函数，
   后果是**服务能启动但一登录就 500**，语法检查抓不到
5. 全部完成后跑第七章的验证清单

**判断"改造是否完整"的最简方法**：跑下面这条命令，应该只有 4 个文件不同。

```bash
diff -rq <上游目录> <部署目录> --exclude=__pycache__ --exclude=.venv --exclude=.env
# 期望输出：
#   Files .../admin/console/index.html and ... differ
#   Only in .../admin/routers: credit_balance.py
#   Files .../admin/security.py and ... differ
#   Files .../admin/server.py and ... differ
```

多了别的文件，说明有改造没被记录，或混进了垃圾文件。

---

## 一、项目是什么

**wb2api**（原名 `workbuddy2api`）是一个协议网关：把 **WorkBuddy / CodeBuddy** 的登录态
包装成标准 API，对外提供 OpenAI、Responses、Anthropic 三种兼容协议。

| 模块 | 说明 |
|---|---|
| 账号池 | 手机号登录、凭证批量导入导出、启停、余额刷新、模型额度与冷却 |
| 协议网关 | `/v1/chat/completions`、`/v1/responses`、`/v1/messages`、`/v1/models` |
| API Key | 创建/停用、积分限额、并发上限、模型分组授权、独占账号绑定 |
| 管理后台 | 网页控制台（账号 / Key / 模型 / 日志 / 定时任务 / 统计） |
| 自动化 | 签到、刷新余额、同步模型、成长任务、token 保活 |

**技术栈**：FastAPI + SQLAlchemy + SQLite(或 MySQL) + Redis(可选)。
前端是**单文件控制台**（`admin/console/index.html`，约 47 万字符的内联 HTML+CSS+JS）。

### 接口约定

- OpenAI 协议 → `Authorization: Bearer <API Key>`
- Anthropic 协议 → `x-api-key: <API Key>`
- 管理后台 → `X-Admin-Token: <JWT>`（部分页面请求用 Cookie `admin_session`）
- 管理接口前缀 `/api/*`，网关前缀 `/v1/*`

### 一个容易踩的机制

`/admin` 有**登录门禁**（`admin/server.py` 的 `_console_allowed()`）：

- 未登录 → 只返回 `admin/static/login.html`（约 12KB 的中性壳页）
- 已登录（有效 Cookie）→ 才返回 `admin/console/index.html`（完整控制台）

**所以用 curl 抓 `/admin` 看到的内容是不完整的**，验证改造是否上线时必须带凭据。

---

## 二、仓库与版本沿革

| 角色 | 地址 | 分支 | 版本 |
|---|---|---|---|
| 上游（现役） | `https://github.com/xiaofan6ya/wb2api` | `master` | 1.16.0 |
| 本仓库改造分支 | `fix/1.16.0-credits-and-password` | — | 1.16.0 |

### 沿革

1. 项目原名 `workbuddy2api`，作者中途改名续作，即现在的 `wb2api`。**同一项目的前后版本**。
2. 曾在旧版基础上自行修复若干问题并发布，后确认上游仍在更新
   （旧版 → 1.16.0，跨 15 个 minor），遂把自研改造重新移植到 1.16.0。

### 防失联

**若上游地址失效**，凭本文档第五章可从任意可获得版本重建全部改造。
第五章代码块是线上运行版本的原样复制，可直接照抄。

---

## 三、部署要点

部署位置、端口、域名等因环境而异，此处只列**必须遵守的约束**：

- 应用端口**只监听回环地址**（如 `127.0.0.1`），对外一律经反向代理或隧道暴露
- 数据库放在**源码目录之外**，这样覆盖升级源码不会碰数据
- 配置文件 `.env` 与虚拟环境 `.venv` 位于源码目录内，**覆盖时必须排除**
- 同机若还跑着其它服务，**任何操作只重启当前正在改动的那个**

具体的目录、端口、域名请查看目标机器的实际部署，不要照抄本文档。

---

## 四、升级流程 SOP

### 4.1 覆盖升级时必须保留的三项

| 路径 | 原因 | 丢失后果 |
|---|---|---|
| `<部署目录>/.env` | 全部配置：数据库路径、JWT 密钥、登录凭据、并发限制 | 服务起不来或行为异常 |
| `<部署目录>/.venv` | Python 虚拟环境 | 需重装依赖，数分钟 |
| `<数据目录>/` | **全部业务数据** | 账号、Key、积分流水、绑定关系全丢 |

**数据库在源码目录之外**，所以"只覆盖源码"天然安全。

### 4.2 标准升级步骤

```bash
# ① 备份（服务运行中也能安全执行）
tar czf /root/backup/wb2api-src-$(date +%Y%m%d-%H%M%S).tar.gz \
  -C <父目录> <源码目录名> --exclude='.venv' --exclude='__pycache__'
cp -a <数据目录>/workbuddy_admin.db /root/backup/workbuddy_admin-$(date +%Y%m%d-%H%M%S).db

# ② 拉新版到临时目录
git clone https://github.com/xiaofan6ya/wb2api /tmp/wb2api-new

# ③ 覆盖，显式排除三类保留项
rsync -a --delete \
  --exclude='.git/' --exclude='.venv/' --exclude='.env' \
  --exclude='__pycache__/' --exclude='*.pyc' \
  /tmp/wb2api-new/ <部署目录>/

# ④ 对比依赖差异后补装
diff /tmp/wb2api-new/requirements.txt <部署目录>/requirements.txt
<部署目录>/.venv/bin/pip install -r <部署目录>/requirements.txt

# ⑤ 先做导入自检（不启动服务，能抓出未定义函数）
cd <部署目录> && .venv/bin/python -c "
import sys; sys.path.insert(0,'.')
from admin.server import app
print('路径总数:', len(app.openapi()['paths']))"

# ⑥ 重启并验证
systemctl restart wb2api && sleep 8 && systemctl is-active wb2api
```

### 4.3 数据库迁移是自动的

新版启动时 `admin/db.py` 的 `init_db()` 会执行：

1. `Base.metadata.create_all()` —— 建缺失的表
2. 一系列 `_ensure_column()` —— 给已有表补新增的列

**低风险，老库可直接升级。** 注意 `create_all` 对**已存在**的表不做任何修改，
所以只能加列、不能改列类型或删列。

### 4.4 环境变量变动规律

上游会持续增删 `.env.example` 条目，规律：

- **新增项**：`admin/config.py` 里都带默认值，不填也能启动
- **「移除」项**：往往只是从示例文件删掉，代码中 `os.getenv()` 仍会读取，
  **旧配置继续有效，不要贸然删除**

判断方法：`grep -rn "变量名" admin/config.py`

### 4.5 一个必须知道的坑：控制台是静态文件

`admin/console/index.html` 通过 `FileResponse` 按请求实时读取，
**改完不需要重启服务**。而 `.py` 文件必须重启才生效。

- 只改前端 → 刷新页面即可
- 改了 `.py` → 重启服务

---

## 五、自研改造清单（施工图）

以下为自研改造，**上游原版没有**，每次升级后都需要重新移植。

按难度排序：5.3 最容易（新增文件，可整体搬迁）、5.1/5.2 中等、5.4/5.5 简单。

---

### 5.1 后台密码：`.env` 指纹仲裁

**目的**

上游原版只要 `.env` 里的 `ADMIN_PASSWORD` 非空，就**无条件覆盖**数据库中的密码。
后果：在网页后台改了密码，**重启服务后被 `.env` 静默回滚**，看起来像"改密不生效"。

**落点**：`admin/server.py`

**改法**：先加常量，再整块替换 `_get_stored_hash()`

在密码指纹键定义之前插入：

```python
#: system_settings 中记录「上一次从 .env 播种的密码哈希」的键。
#: 用途：区分「运维改了 .env」和「用户在后台改了密码」这两种情况。
_ENV_PW_FP_KEY = "admin_password_env_fp"
```

然后**整块替换** `_get_stored_hash()` 函数为：

```python
def _get_stored_hash() -> str:
    """读取后台密码哈希（指纹仲裁版）。

    修复目标：在后台网页改密码后，重启服务不再被 .env 的 ADMIN_PASSWORD 覆盖。

    仲裁规则（按优先级）：
      1. .env 给了密码 且 相对上次播种**没变**  → 数据库说了算（后台改的密码保得住）
      2. .env 给了密码 且 相对上次播种**变了**  → .env 覆盖数据库，并更新指纹
      3. .env 没给密码，库里有历史哈希          → 沿用数据库（不会把自己锁在门外）
      4. 两处都没有                             → 返回空串，login 一律拒绝，绝不空口令登录
    """
    db = None
    try:
        db = SessionLocal()
        row = db.query(SystemSetting).filter(SystemSetting.key == "admin_password").first()
        fp_row = db.query(SystemSetting).filter(SystemSetting.key == _ENV_PW_FP_KEY).first()
        env_pw = settings.ADMIN_PASSWORD or ""

        # ---- 情况 A：.env 显式给了密码 ----
        if env_pw:
            # 判断 .env 是否相对上次播种发生了变化
            env_changed = True
            if fp_row and fp_row.value:
                env_changed = not verify_password(env_pw, fp_row.value)

            if row and row.value and not env_changed:
                # .env 没变 → 数据库说了算（后台改的密码得以保留）
                val = row.value
                if not val.startswith("pbkdf2$"):  # 旧明文 → 迁移为哈希
                    val = hash_password(val)
                    row.value = val
                    db.commit()
                return val

            # .env 变了（或库里还没有）→ .env 覆盖数据库，并更新指纹
            val = hash_password(env_pw)
            if row:
                row.value = val
            else:
                db.add(SystemSetting(key="admin_password", value=val))
            if fp_row:
                fp_row.value = val
            else:
                db.add(SystemSetting(key=_ENV_PW_FP_KEY, value=val))
            db.commit()
            logger.info("后台密码已按 .env 的 ADMIN_PASSWORD 同步（来源：环境配置）")
            return val

        # ---- 情况 B：.env 没给密码，但库里有历史哈希 ----
        if row and row.value:
            val = row.value
            if not val.startswith("pbkdf2$"):
                val = hash_password(val)
                row.value = val
                db.commit()
            logger.warning("ADMIN_PASSWORD 未在 .env 中配置，使用数据库中的后台密码")
            return val
    finally:
        if db is not None:
            db.close()

    # ---- 情况 C：两处都没有凭据 → 拒绝登录（不退化成空口令）----
    return ""
```

**移植注意**

- 上游若改用别的仲裁方案（例如用布尔量判断"是否来自环境变量"），
  **要整块换掉而不是叠加**，否则两套逻辑会打架
- 核心是**能区分「运维改配置」和「用户改密码」**。只做单纯优先级覆盖会走向另一个极端
- `_get_stored_hash()` 之后紧跟的其它函数**不要一起删**（详见 6.2）

**验证**

```bash
sqlite3 <数据目录>/workbuddy_admin.db \
  "select key,length(value) from system_settings where key like 'admin%'"
# 期望看到 admin_password 与 admin_password_env_fp 两行
```

---

### 5.2 改密即踢下线（JWT 密码指纹）

**目的**

上游原版 JWT 只有 `sub` 和 `exp`。改完密码后此前签发的令牌依然有效，
刷新页面还是登录状态，看起来像"密码没生效"。

**落点**：`admin/security.py`

**改法一**：文件头 import 增加 `time`

```python
import hmac
import os
import time
from datetime import datetime, timedelta
```

**改法二**：在 `create_admin_token()` **之前**插入指纹机制

```python
#: 密码指纹缓存：(指纹, 取到时的 monotonic 时间)。
#: verify_admin_token 会在**每个**管理接口请求上调用，必须避免每次都打一次 SQLite；
#: 5 秒的窗口对「改完密码立刻失效」这个诉求完全够用，改密码时会主动失效缓存。
_STAMP_CACHE: tuple[str, float] = ("", 0.0)
_STAMP_TTL = 5.0


def invalidate_password_stamp() -> None:
    """密码变更后主动失效缓存，让旧令牌立刻不可用。"""
    global _STAMP_CACHE
    _STAMP_CACHE = ("", 0.0)


def _password_stamp() -> str:
    """把「当前后台密码哈希」压成一个短指纹，塞进 JWT。

    作用：改密码后，此前签发的所有令牌立即失效（无需重启、无需黑名单）。
    只取哈希的前 16 位做 SHA256，既不泄漏哈希本身，也足够区分。
    """
    global _STAMP_CACHE
    val, ts = _STAMP_CACHE
    if val and (time.monotonic() - ts) < _STAMP_TTL:
        return val
    try:
        from admin.server import _get_stored_hash
        h = _get_stored_hash() or ""
    except Exception:
        h = ""
    stamp = hashlib.sha256(h.encode("utf-8")).hexdigest()[:16] if h else ""
    _STAMP_CACHE = (stamp, time.monotonic())
    return stamp
```

**改法三**：`create_admin_token()` 加 `pv` 字段

```python
def create_admin_token() -> str:
    exp = datetime.utcnow() + timedelta(hours=settings.JWT_EXPIRE_HOURS)
    return jwt.encode({"sub": settings.ADMIN_USERNAME, "exp": exp, "pv": _password_stamp()},
                      settings.JWT_SECRET, algorithm="HS256")
```

**改法四**：`verify_admin_token()` 增加 `pv` 校验（含 `local_shell` 豁免）

```python
def verify_admin_token(token: str | None):
    if not token:
        raise HTTPException(status_code=401, detail="未登录")
    try:
        payload = jwt.decode(token, settings.JWT_SECRET, algorithms=["HS256"])
        local_runtime = os.getenv("WORKBUDDY_DESKTOP") == "1" or os.getenv("WORKBUDDY_ANDROID") == "1"
        if "exp" not in payload and not (local_runtime and payload.get("local_shell") is True):
            raise HTTPException(status_code=401, detail="无效令牌")
        if payload.get("sub") != settings.ADMIN_USERNAME:
            raise HTTPException(status_code=401, detail="无效令牌")
        # 改密码即失效：令牌里的密码指纹必须与当前密码一致。
        # 例外：local_shell 是桌面/安卓原生壳的免密通道（仅本地运行时可用、
        # 且必须无 exp），它本就与密码登录无关，不能因改密被误伤。
        is_local_shell = (local_runtime and payload.get("local_shell") is True
                          and "exp" not in payload)
        if not is_local_shell:
            pv = payload.get("pv")
            if pv is None or pv != _password_stamp():
                raise HTTPException(status_code=401, detail="密码已变更，请重新登录")
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="无效令牌")
```

**改法五**：`admin/server.py` 的 `change_password()` 结尾加失效调用

```python
        db.commit()
    finally:
        db.close()
    # 让此前签发的管理令牌立即失效（改密即登出）
    try:
        from admin.security import invalidate_password_stamp
        invalidate_password_stamp()
    except Exception:
        logger.exception("失效密码指纹缓存失败（不影响改密本身）")
    return {"ok": True}
```

**移植注意**

**`local_shell` 豁免条件必须三条同时满足**：`local_runtime` 为真、
`payload.local_shell is True`、`payload` **无 `exp`**。
漏掉豁免会让打包流程的 `check_runtime` 断言失败（上游曾为此单独发过一个修复提交）。

**验证**

```python
import jwt as pyjwt
payload = pyjwt.decode(tok, settings.JWT_SECRET, algorithms=["HS256"])
assert "pv" in payload          # 签发的令牌应含 pv 字段
# 改密后旧令牌应 401
```

---

### 5.3 额度自查接口 `/credits` `/v1/credits`

**目的**

原版额度查询只在管理后台（需 `X-Admin-Token`）。客户端软件要显示余额时不可能拿后台 JWT，
所以补一个**用 API Key 自证**的只读接口。

**落点**：**新建** `admin/routers/credit_balance.py`（可整体搬迁，90 行原样复制）

```python
"""用 API Key 自查额度余额的公开接口。

背景：项目原有的额度查询只存在于管理后台（`GET /api/keys/{id}/usage`，
需要 `X-Admin-Token`）。客户端软件要显示余额时，不可能拿后台 JWT，
所以这里补一个用 API Key 自证的只读接口。

安全边界（有意收窄）：
  * 只返回**当前 Key 自己**的额度数字，不含账号池、模型、余额分布；
  * 校验方式与 `/v1/*` 完全一致（`hash_key` 比对 `api_keys.key_hash`），
    已停用（revoked）的 Key 一律 401，不泄漏其存在性；
  * 不写 usage_logs —— 查余额不该计入调用量，否则客户端定时轮询
    会把「已用额度」推高，形成自我污染。
"""
from typing import Optional

from fastapi import APIRouter, Depends, Header, HTTPException
from sqlalchemy.orm import Session

from admin.db import get_db
from admin.security import get_key_row

router = APIRouter(tags=["credits"])


def _resolve_key(db: Session, x_api_key: Optional[str], authorization: Optional[str]):
    """同时接受 X-API-Key / X-Api-Key / Authorization: Bearer，与 /v1 保持一致。"""
    raw = x_api_key
    if not raw and authorization and authorization.startswith("Bearer "):
        raw = authorization[7:].strip()
    if not raw:
        raise HTTPException(
            status_code=401,
            detail={"error": {"message": "缺少 API Key", "type": "auth_error"}},
        )
    key = get_key_row(db, raw)
    # 无效与已停用返回同一个 401，避免探测 Key 是否存在
    if not key or key.status != "active":
        raise HTTPException(
            status_code=401,
            detail={"error": {"message": "无效 API Key", "type": "auth_error"}},
        )
    return key


@router.get("/credits")
@router.get("/v1/credits")
def credits(
    db: Session = Depends(get_db),
    x_api_key: Optional[str] = Header(default=None, alias="X-API-Key"),
    x_api_key_lower: Optional[str] = Header(default=None, alias="X-Api-Key"),
    authorization: Optional[str] = Header(default=None),
):
    """返回当前 Key 的额度、已用、剩余与百分比。"""
    key = _resolve_key(db, x_api_key or x_api_key_lower, authorization)

    used = round(float(key.credit_used or 0), 4)
    unlimited = bool(key.unlimited)
    # 无限额时返回一个足够大的占位数字，而不是 null。
    # 原因：RikkaHub 等客户端用 evaluateJsonExpr 取值，null 会被转成空字符串，
    # 界面直接显示一片空白；给个 999999 至少让「剩余」位置有可见数字。
    limit = 999999.0 if unlimited else round(float(key.credit_limit or 0), 4)
    remaining = (999999.0 if unlimited
                 else round(max(0.0, (key.credit_limit or 0) - used), 4))
    percent = None if (unlimited or not limit) else round(used / limit * 100, 2)

    return {
        # 顶层扁平字段：多数客户端用 data.xxx 取值
        "total_usage": used,
        "total_granted": limit,
        "total_available": remaining,
        "usage_percent": percent,
        "unlimited": unlimited,
        "status": key.status,
        # 常见包装字段，兼容 one-api / new-api 风格取值
        "object": "credit_summary",
        "data": {
            "total_usage": used,
            "total_granted": limit,
            "total_available": remaining,
            "usage_percent": percent,
            "unlimited": unlimited,
            "status": key.status,
        },
    }
```

**改法二**：`admin/server.py` 注册路由

import 区加：

```python
from admin.routers import credit_balance  # 用 API Key 自查额度（/credits、/v1/credits）
```

`include_router` 区加：

```python
app.include_router(credits.router)
# 用 API Key 自查额度的公开接口（/credits、/v1/credits），供客户端显示余额
app.include_router(credit_balance.router)
```

**移植注意**

- 依赖 `admin/security.py` 的 `get_key_row()` 与 `ApiKey` 模型的
  `credit_used / credit_limit / unlimited / status` 字段。上游若改了这些名字要同步改
- **`999999` 兜底不能省**。客户端取到 `null` 会渲染成空字符串，
  界面一片空白，用户会以为接口坏了
- 上游 1.16.0 自带 `/v1/balance` 和 `/v1/user/balance`，与本接口**不冲突**，可共存

**验证**

```bash
K="<某个真实 API Key>"
curl -s -H "X-Api-Key: $K" http://127.0.0.1:8790/v1/credits | python3 -m json.tool
# 期望：total_usage / total_granted / total_available / usage_percent / unlimited / data 全在
```

> 取 Key 的方法：`key_full` 字段是 base64，需解码。
> `sqlite3 db "select key_full from api_keys where status='active'"` → `base64.b64decode`

---

### 5.4 导出自动回退明文

**目的**

服务器上没有官方客户端的加密能力，导出时选「加密凭证集」必定失败（HTTP 409），
错误提示让人以为服务坏了。

**落点**：`admin/console/index.html`（前端三处）。后端默认值上游已正确，通常无需改。

**改法一**：导出弹窗的下拉框——明文备份设默认且排第一

```html
<!-- 找到 -->
        <option value="client">官方新版加密凭证集（.jsonl）</option>
        <option value="backup">系统明文备份（.jsonl）</option>
<!-- 替换为 -->
        <option value="backup" selected>系统明文备份（.jsonl）</option>
        ${window.WBMobile ? '' : '<option value="client">官方新版加密凭证集（.jsonl，需服务器配置加密能力）</option>'}
```

**改法二**：批量导出——兜底值改为 `backup`，并加 409 自动重试

```js
// 找到 _fetchExport() 里的这段
    body: JSON.stringify({ ids: [], include_disabled: !!inc, format: $('#expFormat')?.value || 'client' })
  });
  const d = await r.json().catch(() => ({}));
  if (!r.ok) { toast("导出失败：" + (d.detail || r.status), "err"); return null; }
// 替换为
    body: JSON.stringify({ ids: [], include_disabled: !!inc, format: $('#expFormat')?.value || 'backup' })
  });
  const d = await r.json().catch(() => ({}));
  if (!r.ok) {
    // 未配置官方客户端加密能力时（服务器环境常见），自动回退为明文备份重试一次
    if (r.status === 409 && ($('#expFormat')?.value || 'backup') === 'client') {
      const sel = $('#expFormat'); if (sel) sel.value = 'backup';
      toast("加密导出不可用，已自动切换为明文备份重试", "err");
      return _fetchExport();
    }
    toast("导出失败：" + (d.detail || r.status), "err"); return null;
  }
```

**改法三**：单账号导出——同样加 409 降级

```js
// 找到
    const r = await api(`/api/accounts/${id}/export?format=${window.WBMobile ? 'backup' : 'client'}`);
    const d = await r.json().catch(() => ({}));
    if (!r.ok) { toast("导出失败：" + (d.detail || r.status), "err"); return; }
// 替换为
    let r = await api(`/api/accounts/${id}/export?format=${window.WBMobile ? 'backup' : 'client'}`);
    let d = await r.json().catch(() => ({}));
    if (!r.ok && r.status === 409) {
      // 未配置加密能力：自动降级为明文备份，保证无客户端环境下也能导出
      r = await api(`/api/accounts/${id}/export?format=backup`);
      d = await r.json().catch(() => ({}));
    }
    if (!r.ok) { toast("导出失败：" + (d.detail || r.status), "err"); return; }
```

**移植注意**

**必须前后端都查**。上游可能已把后端 `format` 默认值改成 `'backup'`，
但**前端仍硬编码 `format=client`**，导致问题依旧。三处漏一处就还会踩坑。

**验证**

登录后台 → 账号页 → 导出 → 观察：

- 下拉框默认选中「系统明文备份」
- 手动选「加密凭证集」时应提示自动切换并成功下载，而不是报错卡死

---

### 5.5 登录页不预填用户名

**目的**

控制台登录表单曾硬编码 `value="admin"`，**任何打开登录页的人都能直接看到
唯一的管理员用户名**，攻击者只需猜密码。

**落点**：`admin/console/index.html` 的登录表单

```html
<!-- 找到 -->
<input id="username" class="w-full border rounded-lg px-3 py-2.5 mb-3 text-sm" placeholder="用户名" value="admin" />
<!-- 替换为 -->
<input id="username" class="w-full border rounded-lg px-3 py-2.5 mb-3 text-sm" placeholder="用户名" autocomplete="off" />
```

**移植注意**

登录入口有**两个**，都要检查：

- `admin/console/index.html` ← 有预填，必须改
- `admin/static/login.html` ← 未登录时的壳页，通常无预填，仍需确认

检查命令：

```bash
grep -rn 'value="admin"' admin/
```

**验证**

```bash
curl -s https://<你的域名>/admin | grep -o 'id="username"[^>]*'
# 期望输出里没有 value="..."
```

---

<!-- 私有改造占位：本仓库公开版本不含该部分内容。 -->

---

## 六、移植方法论与陷阱

### 6.1 不要照搬行号

补丁必须按**语义**重新落点。行号在版本间会漂移。

优先用这些稳定锚点定位：

- 函数名：`def _get_stored_hash()`、`def change_password()`
- 特征字符串：`id="username"`、`format === 'client'`、`app.include_router(credits.router)`
- 注释块：`/* ==================== 定时任务 ==================== */`

### 6.2 替换函数的致命陷阱（真实教训）

**用锚点区间整块替换函数时，极易误删该区间内上游新增的其它函数。**

真实事故：替换 `_get_stored_hash()` 时，区间取到下一个 `@app.post` 为止，
结果把上游新增的 `_login_fingerprint()` 一并删掉了。该函数在登录流程中被调用。

**症状**：服务能正常启动，**但每次登录都 500**。

**为什么语法检查抓不到**：文件语法完全合法，只是调用了一个不存在的名字。
`py_compile`、`node --check`、AST parse **全部通过**。

**三层防范**：

```bash
# ① 静态分析查未定义名（唯一能抓出这类错误的手段）
pip install --target /tmp/pf pyflakes
PYTHONPATH=/tmp/pf python -m pyflakes admin/server.py admin/security.py

# ② 抽查关键函数是否都还在
for f in _get_stored_hash _login_fingerprint change_username; do
  echo -n "$f: "; grep -c "def $f" admin/server.py
done

# ③ 与上游逐行 diff，确认每一条删除行都是「有意替换」
diff /tmp/wb2api-new/admin/server.py admin/server.py | grep '^<'
```

**并且要验证分析工具本身可靠** —— 故意造一个"调用了不存在函数"的样本，
确认工具能报出来。否则"没报错"不代表没问题。

### 6.3 前端改动必须提取内联 JS 做语法检查

控制台是单文件大 HTML，JS 内联。改完这样验：

```bash
cd <部署目录> && .venv/bin/python - <<'PY'
import re, pathlib
s = pathlib.Path('admin/console/index.html').read_text()
for i, x in enumerate(re.findall(r'<script(?![^>]*\bsrc=)[^>]*>(.*?)</script>', s, re.S)):
    pathlib.Path(f'/tmp/chk_{i}.js').write_text(x)
PY
for f in /tmp/chk_*.js; do node --check "$f" && echo "$f OK"; done
rm -f /tmp/chk_*.js
```

### 6.4 隔离测试环境（改鉴权/密码必做）

**不要直接在线上试**鉴权与密码逻辑。

```bash
mkdir -p /tmp/itest && cd <部署目录>
cp -r admin desktop *.py /tmp/itest/          # desktop/ 是必需依赖，漏了会导入失败
cp -a <数据目录>/workbuddy_admin.db /tmp/itest/test.db

cat > /tmp/itest/.env <<'EOF'
ADMIN_USERNAME=testuser
ADMIN_PASSWORD=KnownTestPass999
ADMIN_JWT_SECRET=known_secret_for_test_32bytes_xx
ADMIN_JWT_EXPIRE_HOURS=24
ADMIN_HOST=127.0.0.1
ADMIN_PORT=8799
ADMIN_DATABASE_URL=sqlite:////tmp/itest/test.db
EOF
```

用 `fastapi.testclient.TestClient` 直接打接口，**不占端口**：

```python
import sys; sys.path.insert(0, '/tmp/itest')
from fastapi.testclient import TestClient
from admin.server import app
with TestClient(app) as client:
    r = client.post('/api/login', data={'username':'testuser','password':'KnownTestPass999'})
    print(r.status_code, r.json())
```

**收尾必做**：`rm -rf /tmp/itest`，并扫描确认测试密码无残留。

### 6.5 状态机必须测"出错后再恢复"

**最容易漏测的一类**：只从干净状态测 happy path，不测二次、三次尝试。

教训来源：曾给某个计数型交互加了防误触发逻辑，通过了 8 种场景测试，
但只测了"从干净状态出发"。实际一旦输错就永久卡死 —— 因为脏状态会累积，
连试 10 次正确序列都无法恢复，只能刷新页面。

**任何有状态的逻辑（计数器、重试、缓存、多步确认），必须补这些用例**：

- 正确序列连做 3 次
- 先制造脏状态，再走正确序列（**第 1 次就该成功**）
- 中途打断
- 边界溢出

### 6.6 用虚拟时钟测时序逻辑

涉及 `setTimeout` 的代码不要用真实等待。抽取真实代码 + 打桩时钟：

```js
let _now = 0, _tid = 0; const _timers = new Map();
globalThis.setTimeout = (fn, ms) => { const id = ++_tid; _timers.set(id, {fn, at: _now + (ms||0)}); return id; };
globalThis.clearTimeout = (id) => { _timers.delete(id); };
function idle(ms) {
  const target = _now + ms;
  for (;;) {
    let best = null;
    for (const [id, tm] of _timers) if (tm.at <= target && (!best || tm.at < best.at)) best = { id, at: tm.at, fn: tm.fn };
    if (!best) break;
    _timers.delete(best.id); _now = best.at; best.fn();
  }
  _now = target;
}
```

**关键**：从**实际文件里抽取**代码来跑，而不是凭记忆重写一份。

---

## 七、验证清单

每次升级或移植后，按顺序执行。

### 7.1 静态检查

```bash
cd <部署目录>

# Python 语法 + 未定义名
.venv/bin/python -c "import ast;[ast.parse(open(f).read()) for f in ['admin/server.py','admin/security.py','admin/routers/credit_balance.py']]"
PYTHONPATH=/tmp/pf .venv/bin/python -m pyflakes admin/server.py admin/security.py admin/routers/credit_balance.py

# 前端内联 JS（见 6.3 命令）
```

### 7.2 导入与路由检查（**不启动服务**）

```bash
.venv/bin/python -c "
import sys; sys.path.insert(0,'.')
from admin.server import app
paths = sorted(app.openapi()['paths'])
print('路径总数:', len(paths))
for p in ['/credits','/v1/credits','/api/admin/password',
          '/api/keys','/v1/chat/completions','/v1/messages','/api/login']:
    print(p, '✅' if p in paths else '❌')
"
```

> **检测方法的坑**：**不要遍历 `app.routes` 判断路径。**
> FastAPI 把路由包装成 `_IncludedRouter` 对象，其 `path` 属性为空字符串，
> 会导致**全部误报为缺失**。**必须用 `app.openapi()['paths']`。**

### 7.3 数据完整性

```bash
.venv/bin/python -c "
import sqlite3
c = sqlite3.connect('<数据目录>/workbuddy_admin.db')
print('账号:', c.execute('select count(*) from accounts').fetchone()[0])
print('Key:',  c.execute('select count(*) from api_keys').fetchone()[0])
print('完整性:', c.execute('PRAGMA integrity_check').fetchone()[0])
print('凭据键:', [r[0] for r in c.execute(\"select key from system_settings where key like 'admin%'\")])
"
```

期望 `integrity_check` 返回 `ok`，凭据键包含 `admin_password`、`admin_password_env_fp`。

### 7.4 服务与公网

```bash
systemctl is-active wb2api
journalctl -u wb2api -n 30 --no-pager | grep -iE "error|exception|startup complete"

curl -s -o /dev/null -w "/admin -> %{http_code}\n" https://<你的域名>/admin          # 期望 200
curl -s -o /dev/null -w "/v1/credits -> %{http_code}\n" http://127.0.0.1:8790/v1/credits  # 期望 401
```

### 7.5 改造完整性

```bash
# 与上游应只有 4 个文件不同
diff -rq /tmp/wb2api-new/admin <部署目录>/admin | grep -v __pycache__

# 确认文档里没有敏感关键词
grep -rniE "内部功能|隐藏入口" README.md BUILD.md docs/*.md
# 期望零命中
```

---

## 八、已知坑与限制

| 现象 | 原因 | 处理 |
|---|---|---|
| 启动日志 ERROR：`/gw` 未挂载 | 新版安全策略：未配 `CONVERTER_API_KEY` 时拒绝挂载无鉴权网关 | **正常行为**，需要时在 `.env` 加该变量 |
| 日志：「未找到本机 WorkBuddy 安装目录」 | 服务器上没有官方客户端，版本号用兜底值 | 固有限制，不影响普通对话 |
| 签到/成长任务被上游 `11128` 拒绝 | 缺少 `X-Device-Token` 设备指纹（需真实客户端） | 固有限制 |
| `.env` 写 `0.0.0.0` 但实际只监听回环 | systemd 启动参数 `--host 127.0.0.1` 覆盖了它 | 当前安全；**不要删掉该启动参数** |
| `app.routes` 查不到路径 | FastAPI 路由包装机制 | 改用 `app.openapi()['paths']` |
| 上游 `.env.example` 删了某变量 | 通常只是文档清理，代码仍读取 | 改前先 `grep` 确认 |
| curl 抓 `/admin` 看不到控制台代码 | 未登录只返回 12KB 中性壳页 | 需带有效 Cookie（这是安全设计） |

### 安全边界

- 应用端口**只监听 127.0.0.1**，公网访问一律走反向代理或隧道
- **不要把备份文件外传**：数据库备份内含**完整 API Key**（`key_full` 字段）
- 推送用的 GitHub 令牌**不要写进 remote URL**（会明文存进 `.git/config`）。
  用 `GIT_ASKPASS` 或凭据管理器

---

## 九、禁止事项

1. **不修改、不查看、不删除 root 用户的密码与账户**
2. **不删除、不禁用当前登录账户**
3. **未经明确许可，不切换到其他用户**
4. **不停止同机其它生产服务**；只重启当前正在改动的那个
5. **不动 `ADMIN_HOST` 相关的 systemd 启动参数**
6. **不把明文密码、API Key、JWT 密钥写进任何文档或聊天记录**
7. 生产库上的破坏性验证禁止执行；需要时用 `/tmp` 副本（见 6.4）

---

## 十、改动记录

| 日期 | 版本 | 内容 |
|---|---|---|
| 2026-11-01 | 1.1.0 | 自研补丁首发：密码仲裁、改密踢下线、额度自查、无限额兜底、导出回退 |
| 2026-11-07 | 1.16.0 | 上游覆盖升级；上述改造全部重新移植；登录页移除用户名预填（5.5） |
| 2026-11-07 | 1.16.0 | 推送改造分支 `fix/1.16.0-credits-and-password` 到本仓库 |

<!-- 下次改动后在此追加一行 -->
