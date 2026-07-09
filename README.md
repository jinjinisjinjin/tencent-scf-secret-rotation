# tencent-scf-secret-rotation

轮换部署在腾讯云 SCF 上的微信公众号机器人密钥（AppSecret / MP_TOKEN）的避坑指南技能。

## 何时需要
- AppSecret 泄露 / 想作废旧密钥
- 想更换 MP_TOKEN
- 微信「服务器配置」提交验证失败（多半两端 Token 不一致）

## 铁律：顺序不能反
1. 先改**云端**（腾讯云控制台环境变量 `MP_APPSECRET` / `MP_TOKEN`）→ 保存并部署
2. 再改**公众号后台「服务器配置」Token** → 提交

反了微信一验证就对不上，直接失败。

## 步骤
1. 公众号后台「开发接口管理」→ AppSecret「重置」→ 扫码 → **立刻复制**（只显示一次）。
2. 腾讯云函数「函数配置 → 环境变量」改 `MP_APPSECRET`=新值、`MP_TOKEN`=新随机串 → 保存并部署。
3. 公众号「服务器配置」Token 改成同一新串 → 提交。
4. 发消息验证回复正常。

## 关键点
- 云端走环境变量注入 → **轮换不用重传 zip**。
- AppSecret 与 Token 是两个独立东西，各自轮换。
- 新 AppSecret 仅显示一次，复制后马上更新云端，否则依赖 access_token 的功能全挂。

## 相关
- `tencent-scf-flask-deploy` — 初始部署流程（若同账号下另有该仓库）
- `github-upload-skill` — 把代码/文档上传到 GitHub 的方法
