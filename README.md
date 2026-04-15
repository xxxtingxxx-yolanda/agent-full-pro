# Agent Full Pro (Flutter / App)

一套可直接落地的 Agent 交付规则，目标是把“能跑”升级为“可持续交付”：  
阶段化推进 + 状态可恢复 + 证据化验证 + 可复用沉淀。

---

## 1. 适用人群
1. Flutter / App 团队，希望把 Agent 从“写代码助手”升级为“交付系统”。
2. 需要可审计交付（有阶段、有证据、有回退点）。
3. 需要兼容两类团队：
- 有 MCP 环境（mobile MCP / Playwright / Context7）。
- 无 MCP 环境（Android Studio / CLI 等价验证）。

---

## 2. 核心特性
1. Simple / Complex 双模式：小任务轻流程，大任务全流程。
2. `project_state.md` 单一真相来源：跨会话可恢复。
3. 反“过早完成”机制：无验证证据不允许交付。
4. UI 质量门禁：UI 不合格视为未完成。
5. 无 MCP 兜底：Android Studio + `integration_test` + 冒烟清单可等价通过。

---

## 3. 目录结构
```text
agent_full_pro/
├─ AGENTS.md
├─ bootstrap.md
├─ flutter_ui_rules.md
├─ project_state.md
├─ docs/
│  ├─ PRD.md
│  ├─ BRD.md
│  └─ gates.yaml
├─ templates/
│  ├─ project_state.template.md
│  ├─ PRD.template.md
│  ├─ BRD.template.md
│  ├─ gates.template.yaml
│  └─ smoke_test_checklist.template.md
├─ examples/
│  └─ project_state.example.md
└─ skills/
```

---

## 4. 5 分钟上手
1. 把本目录放到你的项目根目录（保留文件名不改）。
2. 打开并阅读 `AGENTS.md`、`bootstrap.md`、`flutter_ui_rules.md`。
3. 填写 `project_state.md` 的任务元信息、任务级别和验证通道。
4. 按规则执行首轮启动（见 `bootstrap.md`）。
5. 每轮结束回写 `project_state.md`。

---

## 5. 任务模式说明
### Simple（轻量任务）
适用：小改动、UI 微调、局部修复。  
最小验证：`flutter analyze` + 相关测试 + 设备/模拟器冒烟。

### Complex（复杂任务）
适用：新功能闭环、跨模块重构、持久化/网络/支付等风险较高任务。  
默认验证：MCP + Android Studio 双通道。  
无 MCP 时：必须补 Android Studio/CLI 等价验证证据。

---

## 6. 测试与验收矩阵
### 有 MCP
1. 自动化：`flutter analyze` + `flutter test` + （建议）`integration_test`
2. 交互验收：mobile MCP
3. 证据：MCP 操作路径 + 结果记录

### 无 MCP
1. 自动化：`flutter analyze` + `flutter test` + `flutter test integration_test`
2. 交互验收：Android Studio 模拟器/真机（或 adb 驱动）
3. 证据：截图/录屏/日志 + 冒烟清单

---

## 7. 模板使用
1. `templates/project_state.template.md`：新项目初始化状态模板。
2. `templates/PRD.template.md`：Complex 任务产品定义模板。
3. `templates/BRD.template.md`：Complex 任务业务规则模板。
4. `templates/gates.template.yaml`：Complex 任务门禁模板。
5. `templates/smoke_test_checklist.template.md`：无 MCP 时手工冒烟模板。

---

## 8. 开源发布建议
1. 将该目录作为独立仓库根目录或子目录发布。
2. 保留 `LICENSE` 与本 README。
3. 若你有团队私有偏好，请写在 `examples/`，避免污染通用模板。
4. 每次规则升级，先更新模板再更新主规则，避免引用漂移。
5. 发布前跑一遍 `RELEASE_CHECKLIST.md`。

---

## 9. 许可证
见 [LICENSE](./LICENSE)。
