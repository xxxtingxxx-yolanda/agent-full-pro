# skills/find_skill.md

## 1. 作用
为当前阶段选择最小且正确的 skill/tool 组合，避免工具重叠和误用。

---

## 2. 触发条件
1. 新任务启动
2. 阶段切换
3. 当前工具无法解决问题

---

## 3. 输入
1. 当前阶段目标（来自 `project_state.md`）
2. 子问题列表（调研/开发/测试/UI/交付）
3. 可用 skills 与 MCP

---

## 4. 执行步骤
1. 先拆子问题（每项 1 句）
2. 子问题映射到能力类型
3. 按工具矩阵匹配首选工具
4. 检查是否有重叠工具（避免同一步并行冲突）
5. 确认最小必要组合
6. 记录选用/不选理由

---

## 5. 工具选择矩阵（新增）
1. 官方 API 与规范：Context7
2. 网页调研与 UI 参考：Playwright
3. 移动交互验证：mobile MCP
4. 提交回退与阶段冻结：git_checkpoint
5. UI 打磨：ui_polish_pro
6. UI 结项审查：ui_review
7. 长任务控制：context_control
8. 质量门禁判定：self_review_and_scoring
9. Complex 任务设备验证：mobile MCP（优先）+ Android Studio（等价复检）

规则：同一步骤若两个工具职责重叠，优先单一主工具，另一个仅补证据。Simple 任务优先最小组合，Complex 任务优先完整验证链路。

---

## 6. 输出模板
- 子问题拆分：
1.
2.
3.
- 选用 skills/tools：
1. 名称 / 负责事项 / 选择原因
2.
- 放弃选项及原因：
1.

---

## 7. 注意事项
1. 工具误选会造成 token 浪费和阶段偏航
2. 工具选择结果必须写入 `project_state.md`
