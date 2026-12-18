# 2026-12-13 签到业务反机器人拒绝排查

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
