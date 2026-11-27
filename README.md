# 恶魔轮盘（Buckshot Roulette）PHP 8.2 + MySQL 版

## 部署
1. 站点根目录指向 `public/`，`src/`、`sql/` 不要放在可被访问的目录下。
2. 导入 `sql/schema.sql` 到数据库 `game_talangs_cn`。
   （老库升级：执行文件末尾的两条 ALTER TABLE 补 `guest_token`、`log_foe` 列。）
3. 设置配置：直接改项目根目录的 **`config.php`**（里面每一项都有中文注释）。
   也可以不填、改用环境变量（Docker / 宝塔用）；两种方式都填时以 config.php 为准。
   ★ 改完后执行 `chmod 600 config.php`，并且不要把它上传到公开仓库。
   ```ini
   db.host / db.port / db.name / db.user / db.pass   ; 数据库连接
   app.https       = false  ; 配好 SSL 证书后改成 true
   app.allow_guest = true   ; false = 必须登录才能玩
   app.trust_proxy = ''     ; 用了 Nginx/CDN 反代就填反代 IP，例如 127.0.0.1
   app.secret      = ''     ; 留空自动生成，存在 .secret 文件里
   ```
   环境变量写法：
   ```sh
   DB_HOST=127.0.0.1 DB_PORT=3306
   DB_NAME=game_talangs_cn
   DB_USER=game_talangs_cn
   DB_PASS='你的数据库密码'
   APP_SECRET='一串随机字符串'      # 必填
   APP_HTTPS=true                  # 有 HTTPS 时开启（HSTS + Secure Cookie）
   ALLOW_GUEST=true                # false = 必须登录才能玩
   TRUST_PROXY='127.0.0.1'         # 反代 IP；只有它发来的 X-Forwarded-For 才被信任
   ```
   Nginx 可用 `fastcgi_param DB_PASS "...";` 传入；Apache 用 `SetEnv`。
4. 需要 PHP ≥ 8.2 与 `pdo_mysql`、`mbstring` 扩展。
5. 建议 Nginx 限流：`limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;` 作用于 `/api/`。

## 公开部署安全设计
| 措施 | 说明 |
|---|---|
| 对局归属校验 | 每局绑定 `user_id` / `guest_token`，每次操作都校验；对不上一律回“对局不存在”，无法枚举 |
| 对局编号 | 只存在服务器会话里，请求体里的 `gid` 被忽略 |
| CSRF | 所有写操作校验每会话 32 字节随机令牌，服务端每次响应轮换 |
| 密码 | `password_hash`（bcrypt）存储，登录用 `password_verify` + 常量时间比较；不存在时也走一次校验，防用户名枚举 |
| 限流 | 登录/注册 10 次/5 分钟、请求 240 次/分钟（可按 IP，支持反代白名单） |
| 会话 | `use_strict_mode`、HttpOnly、SameSite=Lax、登录后 `regenerate_id` |
| 响应头 | CSP、`X-Frame-Options: SAMEORIGIN`、`nosniff`、`no-referrer`、COOP、HTTPS 下 HSTS |
| 信息隔离 | 弹药顺序只在数据库；战报分玩家/庄家两份，放大镜、手机、逆转器的结果只写给看到它的一方 |
| 上传/文件 | 项目不含任何上传功能；`public/` 只有入口和页面 |
| 数据库账号 | 只授予该库 `SELECT,INSERT,UPDATE,DELETE`，不要给 `DROP/GRANT` |
| 错误处理 | 生产环境 `display_errors=0`，详情只写日志 |

## 玩法（对齐原版）
- 三轮：2 / 4 / 6 点生命；第 2 轮各发 2 件道具，第 3 轮各 4 件，可跨轮保留。
- 第三轮任一方 ≤2 血进入猝死：血量隐藏、香烟失效。
- 朝自己空包 → 继续行动；其余情况换手。手铐在“交出回合”处统一消耗，最多叠 2 层。
- 弹巢打空立刻当面重新装弹，道具保留；手锯在下一发实弹后失效。
- 难度只影响荷官 AI：简单不看弹，普通/困难在服务端内部看弹推理，结果不下发。

## 测试情况
- 用与 PHP 引擎逐行对应的模拟器跑了 easy/normal/hard 各 3 万局自动对打：无卡死、无负血量/负弹数，玩家视角零泄露。
- 发现并修复：肾上腺素在对方无可偷道具时会报错。
- 未做：真机 PHP + MySQL 部署验证（当前环境无法安装 PHP/MySQL），建议部署后再完整玩一局。
