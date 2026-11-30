# 影刀 RPA 机器人监控

[![CI](https://github.com/Cyxiaobin/yingdao-robot-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/Cyxiaobin/yingdao-robot-monitor/actions/workflows/ci.yml)
[![Deploy SaaS](https://github.com/Cyxiaobin/yingdao-robot-monitor/actions/workflows/deploy-saas.yml/badge.svg)](https://github.com/Cyxiaobin/yingdao-robot-monitor/actions/workflows/deploy-saas.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

把影刀（ShadowBot）里机器人的运行情况搬到手机上，不用回工位就能看流程跑完没有、失败是什么原因。

提供两个版本，按需选一个：

| | 本地部署版 | SaaS 版（纯前端） |
|---|---|---|
| **适合谁** | 企业内网，多人共用，需要权限管控 | 个人使用，或者没有自己服务器的场景 |
| **部署方式** | 私有服务器 / 局域网 | GitHub Pages，零成本 |
| **后端** | FastAPI 中转，持有影刀密钥 | 无后端，浏览器直连影刀 API |
| **账号体系** | 自建（管理员 + 普通用户） | 无，用自己的影刀 ID + KEY 登录 |
| **实时通道** | WebSocket + 5 秒轮询 | 前端轮询（间隔 3–60 秒可配） |
| **凭证存储** | 服务端 `.env` | 浏览器 localStorage |

两个版本功能完全对齐：看板 / 异常 / 应用 / 设置四个面板，支持查看详情、错误日志、失败截图、重试流程、停止运行、搜索并运行已发布流程。

---

## SaaS 版（推荐，开箱即用）

直接访问 → **[https://cyxiaobin.github.io/yingdao-robot-monitor/](https://cyxiaobin/yingdao-robot-monitor/)**

打开页面后输入你的影刀 AccessKey ID 和 Secret，浏览器会直接连接影刀开放 API，数据不经过任何中间服务器。

**怎么拿凭证：** 影刀控制台 → 高级设置 → API KEY 管理 → 创建平台级 KEY。需要影刀企业版，社区版接口不通。

**安全说明：** 凭证只存在你当前浏览器的 localStorage 里，不会上传到任何第三方。请勿在公共电脑上使用。

**自己部署：** Fork 这个仓库，在仓库 Settings → Pages → Source 选「GitHub Actions」。之后每次改 `saas/` 目录内容推送到 `main`，Actions 会自动重新部署。

---

## 本地部署版

一个跑在自己服务器上的小服务，手机不直接连影刀，中间隔一层自己的后端：

```
微信小程序 ─┐
            ├─ WebSocket / REST ─→ 后端(FastAPI) ─→ 影刀开放 API
浏览器看板 ─┘                      5 秒轮询 + 终态回调
```

好处是影刀的 `accessKeySecret` 只存在你自己服务器上，小程序和浏览器都拿不到。后端每 5 秒拉一次状态，有变化才往手机推，所以手机端不用一直发请求。

### 界面

<table>
  <tr>
    <td align="center"><b>看板</b></td>
    <td align="center"><b>异常</b></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/01-dashboard.png" width="280"></td>
    <td><img src="docs/screenshots/02-alarms.png" width="280"></td>
  </tr>
  <tr>
    <td align="center"><b>应用（搜索并运行流程）</b></td>
    <td align="center"><b>设置</b></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/03-apps.png" width="280"></td>
    <td><img src="docs/screenshots/04-settings.png" width="280"></td>
  </tr>
</table>

截图仅用于展示界面布局；运行时看板只展示后端返回的实际数据。

### 能做什么

**看板**

- 概览四个数：在线机器人、今日运行次数、成功率、未处理异常
- 机器人列表，每台显示在线 / 运行中 / 空闲 / 离线
- 三段筛选：机器人、运行中、已完成
- 运行记录按时间轴排，点一条展开详情

**异常**

- 失败和超时单独放一个标签页
- 每条异常能看错误备注、错误日志、失败当时的截图
- 确认后直接重试
- 处理过的可以标掉

**远程操作**

- 搜已发布流程，选机器人，启动
- 运行中的流程可以停止
- 所有写操作都要点两次确认，也能用配置一把全关

**账号（仅本地部署版）**

- 登录才能用，密码存加盐哈希
- 管理员能加、删普通用户，能重置别人密码
- 普通用户只能看。启动、停止、重试这些只有管理员能点

### 跑起来

**启动看板**

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env
```

在 `backend/.env` 中填写影刀企业版 API KEY：

```ini
YINGDAO_ACCESS_KEY_ID=你的 accessKeyId
YINGDAO_ACCESS_KEY_SECRET=你的 accessKeySecret
```

启动：

```bash
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

然后：

- 浏览器打开 `http://localhost:8000`，根路径会跳到 `/board`
- 接口文档在 `http://localhost:8000/docs`

第一次会弹登录，默认账号 `admin` / `admin123`。进去之后第一件事是改密码。

**手机上看**

1. 微信开发者工具导入项目根目录，`project.config.json` 里已经设好 `miniprogramRoot`
2. 详情 → 本地设置 → 勾上「不校验合法域名」
3. 改 `miniprogram/utils/constants.js` 里的 `dev.restBase`，换成自己电脑的局域网地址
4. 工具栏点「编译」，再点「真机调试」扫码

普通「预览」的二维码仍然会校验域名，HTTP 局域网地址会被微信拦掉，得走真机调试。

### 配置

全部写在 `backend/.env`。

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `YINGDAO_ACCESS_KEY_ID` | 空 | 影刀开放 API 凭证 |
| `YINGDAO_ACCESS_KEY_SECRET` | 空 | 同上，这个绝对不能提交 |
| `YINGDAO_BASE_URL` | `https://api.yingdao.com` | 专有云换成自己的地址 |
| `SUPER_ADMIN_USERNAME` | `admin` | 第一次建账号库时创建的超管 |
| `SUPER_ADMIN_PASSWORD` | `admin123` | 上线前必须改 |
| `AUTH_REQUIRED` | `1` | 设 `0` 关掉全站登录，只用于本地调试 |
| `ENFORCE_PASSWORD_CHANGE` | `1` | 没改过初始密码时，只允许调改密接口 |
| `ADMIN_TOKEN` | 空 | 改影刀凭证时要额外带的口令 |
| `CALLBACK_TOKEN` | 空 | 影刀回调校验，上线必配 |
| `ALLOW_REMOTE_CONTROL` | `1` | 设 `0` 关掉所有写操作 |
| `STRICT_REAL` | `0` | 设 `1` 时没有真实凭证会拒绝启动 |
| `ENABLE_POLLER` | `1` | 设 `0` 关掉后台轮询 |
| `POLL_INTERVAL` | `5` | 轮询间隔，单位秒 |
| `SESSION_TTL_HOURS` | `12` | 登录态有效期 |

### 部署到服务器

照着 `deploy/` 里的模板改。有几件事不做会留坑：

1. `backend/.env` 里 `SUPER_ADMIN_PASSWORD`、`CALLBACK_TOKEN`、`ADMIN_TOKEN` 都要配，`STRICT_REAL` 设成 `1`
2. Nginx 用 `deploy/nginx.conf.example`。日志格式只记 `$uri`，不要带 `$args`
3. `/ws` 要透传 `Upgrade` 和 `Connection` 头
4. 用 `deploy/yingdao-monitor.service` 交给 systemd 管，`.env` 权限设 600
5. 小程序正式版必须 HTTPS + wss、域名已备案、后台配好合法域名

### 接口

| 端点 | 方法 | 说明 |
| --- | --- | --- |
| `/`、`/board` | GET | 看板页面 |
| `/health` | GET | 健康检查 |
| `/api/auth/login` | POST | 登录 |
| `/api/auth/me` | GET | 查登录态 |
| `/api/auth/logout` | POST | 吊销当前 token |
| `/api/auth/password` | POST | 改自己的密码 |
| `/api/auth/users` | GET / POST | 账号列表 / 新建普通用户（管理员） |
| `/api/auth/users/{username}` | DELETE | 删账号（管理员） |
| `/api/auth/users/{username}/reset` | POST | 重置别人密码（管理员） |
| `/api/snapshot` | GET | 全量快照，只含当天 |
| `/ws` | WS | 实时推送 |
| `/api/apps/search` | GET | 搜已发布流程 |
| `/api/apps/refresh` | POST | 强制刷新流程目录（管理员） |
| `/api/control/start` | POST | 启动流程（管理员） |
| `/api/control/retry` | POST | 重试异常流程（管理员） |
| `/api/control/stop-by-task` | POST | 停止运行中的应用（管理员） |
| `/api/run/{taskUuid}/detail` | GET | 失败备注和截图地址 |
| `/api/run/{taskUuid}/logs` | GET | 按任务查错误日志 |
| `/api/bot/{uuid}/logs` | GET | 查机器人最近一次运行的日志 |
| `/api/settings` | GET | 当前配置 |
| `/api/settings/test` | POST | 试一次连通性（管理员） |
| `/api/settings/credentials` | POST | 保存凭证并热生效（管理员） |
| `/api/callback` | POST | 影刀终态回调入口 |

影刀接口的字段和踩过的坑写在 `docs/字段对照表.md` 里。

### 测试

```bash
cd backend && python -m pytest            # 97 passed
node --test miniprogram/tests/*.test.js   # 54 passed
node miniprogram/tests/static-check.js    # 静态自检
```

CI 每次 push 和 PR 都会跑这三组。

---

## 已知限制

- 本地部署版只能单实例跑。登录态和告警去重计数都在进程内存里，开两个实例互不相通
- 概览只统计影刀最近 50 条运行记录，单日跑超过 50 次会低估
- 回调入口没验证过。没配之前实时性全靠轮询
- 机器人离线时查不到日志
- 流程目录缓存 60 秒，新发布的流程最多等一分钟
- SaaS 版凭证存在浏览器 localStorage，换浏览器或清缓存需要重新输入

## 说明

这是内部运维工具，不是通用 SaaS。启动、重试、停止这些操作会在你的影刀环境里真的执行。

项目跟影刀官方没有关系，只调用它的公开接口。

出问题请开 issue。安全相关的问题看 [SECURITY.md](SECURITY.md)，不要公开披露。

## 许可

[MIT](LICENSE)
