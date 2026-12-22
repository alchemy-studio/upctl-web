# Project Memory (Compact)

1) 本仓是 upctl-web。原 CLAUDE.md 软链到 plan_skills。ticketweb 已归档。
2) 生产构建必须带约定 VITE 变量。缺变量会把 API 指到错误地址。
3) 部署前确认 dist 来自本仓，并检查 localhost 与 deploy_ver。
4) LoginView 的二维码初始化必须放在 nextTick。
5) 不把 wx_secret 或 PAT 写入本仓。布局真源是 `.agent/`。
