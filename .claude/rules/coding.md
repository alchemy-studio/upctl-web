<!-- generated-from: .agent/rules/coding.md -->

# 编码规范

- 生产构建必须带约定的 `VITE_*` 环境变量，禁止裸跑 `npx vite build`。
- `LoginView` 在 `v-if="showWxQr"` 后须于 `nextTick` 中调用 `initWxQr()`。
- 部署前确认 `dist/` 属于本仓，不是其它前端产物。

