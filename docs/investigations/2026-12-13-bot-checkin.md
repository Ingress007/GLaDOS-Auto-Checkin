# 2026-12-13 签到业务反机器人拒绝排查

## 2026-12-18 更新：纯 HTTP challenge+proof 仍被拒，上游已宣告终止

- 已把签到改回上游 #26 的纯 HTTP 方案（`GET /api/user/checkin/challenge` → 等 2.6 秒 →
  `sha256(nonce + ".glados-observe-v1")` → 带 nonce/proof 提交），不启动浏览器。
- 实测 [run 50310404513](https://github.com/Ingress007/GLaDOS-Auto-Checkin/actions/runs/50310404513)：
  缓存复用成功（未发验证码）、challenge 已取得（日志“已获取签到 challenge，等待 2.6 秒后提交”），
  仍返回 `Bot check-in is not allowed (-1 point).`，总积分 436。
  说明 code=6 与 nonce/proof、Turnstile 令牌无关。
- 上游 [MZRidaz/GLaDOS-Auto-Checkin](https://github.com/MZRidaz/GLaDOS-Auto-Checkin) 当前 main 已在
  README 写明：“glados 官方增加了对 GitHub bot IP 的限制，导致无法签到……本项目终。”
  上游 12-13 曾提交 `3408f28 修复签到风控拦截`（curl_cffi Chrome 指纹 + `PROXY_URL` 前置代理），
  随后 `8c7c762` 回滚，最终 main 回到 2026-11-01 版本（无 challenge、无 curl_cffi）。
- 结论：失败来自 GitHub 托管 runner 出口 IP 被风控，不是缺 challenge/proof。
  真正可行的方向是更换出口：前置代理（`PROXY_URL`）、自建 runner 或本地/家用网络定时运行。
- 该次测试使账号扣除 1 积分，因此工作流已再次 `disabled_manually`，避免每日定时持续扣分。

## 2026-12-18 晚：家宽 + 真实 Chrome 签到成功（+12 分）

- 结论修正：`code=6 Bot check-in is not allowed` 只出现在 GitHub Actions 出口 IP；
  家宽出口不再被风控，全程未再扣分（积分 436 → 448）。
- 家宽实测链路（三个独立卡点，逐个定位）：
  1. 路由器直连（`--resolve` 到真实 IP，绕过 OpenClash fake-ip）提交 `token/nonce/proof`
     → `code=4 reason=device-mismatch`（`loginDevice=Windows`、`currentDevice=Other`）。
     补上 Chrome 的 `sec-ch-ua-platform: "Windows"` 等 client hints 头后该错误消失。
  2. 之后变成 `code=5 reason=turnstile`
     （`Cloudflare verification failed. Nothing was recorded — please retry.`）：
     challenge 会返回 `turnstile: "0x4AAAAAAFF5pkT0bg7fX7nw"`，必须由真实浏览器完成 Turnstile。
  3. Playwright 启动的 Chrome 默认 `navigator.webdriver=true`，Turnstile 永久停在「Verifying...」。
     启动参数加 `--disable-blink-features=AutomationControlled` 后自动通过（实测 6~15 秒）。
  4. 早于 15 秒点击验证框会打断 Turnstile 的自动验证，因此把勾选操作延后到 15 秒后；
     headless 模式无法通过 Turnstile，必须使用有界面的 Chrome。
- 最终成功日志：`签到验证参数: nonce=True, proof=True, Turnstile=True, 状态=ok` →
  `code=0, "Checkin! Got 12 Points"`（后续复跑为 `code=1 repeated`，即已签到）。
- 路由器（Kwrt 25.12 / aarch64，无 python，curl + jsonfilter + sha256sum）无法解决 Turnstile，
  仅保留了 DNS 直连规则：`/etc/config/dhcp` 增加
  `server=/glados.cloud/223.5.5.5`、`server=/challenges.cloudflare.com/223.5.5.5`（绕开 fake-ip）。
- 现网运行方式：本机 Windows 计划任务 `GLaDOS-Auto-Checkin`，每日 09:17 运行
  `C:\Users\ingress\.glados\run-checkin.ps1`（有界面 Chrome，`COOKIES` 来自
  `~/.glados/cookie.txt`，日志 `~/.glados/checkin-YYYYMMDD.log`）。

## 当前结论

原 `GLaDOS Auto Checkin` 工作流已通过 GitHub API 禁用，状态为
`disabled_manually`。在确认服务端允许并验证新流程之前保持暂停。
尚无证据证明自动签到已恢复，不能将只读诊断成功当成签到成功。

## 已核实的证据

- [此前成功运行](https://github.com/Ingress007/GLaDOS-Auto-Checkin/actions/runs/48580073693)
  的四账号均成功；[第一次失败](https://github.com/Ingress007/GLaDOS-Auto-Checkin/actions/runs/48825159245)
  四账号均返回 `code=6`、`Bot check-in is not allowed (-1 point).`，各扣1积分。
  [最近失败](https://github.com/Ingress007/GLaDOS-Auto-Checkin/actions/runs/48992602393)
  仍全部返回 `code=6`。不要反复提交签到来测试猜测。
- 账号 Cookie 均有效，页面取得 nonce、proof、Turnstile 参数。
  通知、缓存和65项离线测试正常；问题发生在实际签到业务接口。
- 远端 `e577ac3` 相对 `e4f1cd4` 只有空保活提交，无文件差异。
- 只读检查 [官网公开前端](https://glados.cloud/console/checkin)：当前仍是
  GET challenge、等待至少2.5秒、官网生成 proof、Turnstile 绑定 nonce，
  最终发送 token / nonce / proof / tsState / turnstile。
  没有发现可明确归因于脚本漏传的新字段；脚本本来也交由官网页面生成这些参数。
- 前端证据：
  [签到页面组件](https://glados.cloud/static/js/main~189dec1b.fbe1c075.chunk.js)、
  [proof 辅助模块](https://glados.cloud/static/js/main~4ce9bdcd.6af57184.chunk.js)。

## 尚不能确定

服务端没有公开 `code=6` 的具体判定信号。现有日志不足以区分出口网络、
浏览器环境或其他服务端规则；不能直接认定 GitHub IP 被封，也不能保证换
Cookie、换浏览器或增加延时能解决。持有 Turnstile 令牌不等于服务端认可签到。

## 不提交签到的验证方式

独立 `GLaDOS Read-only Diagnostics` 只支持手动触发，固定执行
`--check-challenge --no-exchange --account-limit 1`。原签到工作流保持禁用。
只恢复现有密文缓存，不登录、不发验证码、不兑换、不推送、不保存缓存。
浏览器只观察页面加载，拦截跨域在内的写请求。诊断不会操作人机验证框，
因诊断边界而未完成验证属于预期情况。
诊断输出 challenge 的 HTTP 状态、验证资源状态和是否提交过签到。
每条被拦截的写请求单独记录 HTTP 方法、公开域名和脱敏路径。
签到等已知固定路径可以识别，其余路径段和未知域名会打码。
日志不包含查询参数、请求头或请求体。

本地回归使用模拟 HTTP 服务验证后台及跨域签到写请求都被拦截；模拟响应中的
签到成功/失败只是测试数据，不代表线上接口已验证。

在“不实际签到”的约束下，可以核对页面及会话兼容性，但无法证明会触发扣分的
业务接口是否接受自动请求。因此没有恢复定时签到。
