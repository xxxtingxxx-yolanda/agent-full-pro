# Contributing

## 1. 提交前检查
1. 所有规则引用路径有效（无死链）。
2. `AGENTS.md` 与 `skills/*.md` 不冲突。
3. `templates/` 与 `docs/` 同步更新。
4. 示例文件不包含隐私或项目专有信息。

## 2. 变更范围建议
1. 新增流程规则：优先写入 `AGENTS.md`，细节下沉到 `skills/`。
2. 新增门禁：同步更新 `templates/gates.template.yaml`。
3. 修改启动逻辑：同步更新 `bootstrap.md` 与 `project_state` 模板字段。

## 3. Pull Request 建议说明
1. 变更动机（Why）
2. 变更内容（What）
3. 兼容性影响（Compatibility）
4. 升级指引（Migration）
