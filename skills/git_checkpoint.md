# skills/git_checkpoint.md

## 1. 作用
建立可靠回退点，并通过工程门禁防止“跳过检查提交”。

---

## 2. 触发条件
1. 进入大改前（重构、批量替换）
2. 阶段完成后（至少每个 Phase 一次）
3. 修复高风险缺陷前

---

## 3. 输入
1. 本轮目标范围
2. 目标文件列表
3. 本轮验证结果

---

## 4. 执行步骤
1. 清点改动，剔除无关文件
2. `git add` 本轮相关文件
3. 验证本轮质量门禁（测试/静态检查/必要脚本）
4. `git commit`（不允许绕过 hooks）
5. 记录哈希、范围、回退策略到 `project_state.md`

---

## 5. 反作弊规则（新增）
1. 禁止 `git commit --no-verify`
2. 禁止“已知失败但先提交再说”
3. 若 hook 失败，必须修复根因，不得绕过

违反任一条，直接判定该轮未完成。

---

## 6. 建议工程门禁
1. pre-commit：lint + format + related tests
2. pre-push：full tests（按项目规模可选）
3. 提交信息检查（type + summary）

---

## 7. 提交信息规范
格式：`<type>: <what + why>`

示例：
1. `feat: add context health checks to agent loop`
2. `refactor: separate ui polish and ui review responsibilities`
3. `test: add regression for invalid-input flow`

---

## 8. 输出模板
- checkpoint hash：
- 变更范围：
- 质量门禁结果：
- 回退策略：

---

## 9. 注意事项
1. 没有 checkpoint 视为不可回退
2. 不可回退的状态不得进入交付阶段
