# Open Source Release Checklist

## 1. 内容完整性
- [ ] `README.md` 可独立说明用法
- [ ] `LICENSE` 已存在
- [ ] `AGENTS.md` / `bootstrap.md` / `flutter_ui_rules.md` 引用路径可用
- [ ] `templates/` 与 `docs/` 已同步

## 2. 隐私与样例
- [ ] 示例文件不包含私有项目、账号、密钥
- [ ] 真实项目状态已移出模板文件

## 3. 验证通道
- [ ] 明确 Simple / Complex 分流
- [ ] 明确有 MCP 与无 MCP 的等价验证路径
- [ ] Android Studio/CLI 冒烟模板可用

## 4. 发布动作
- [ ] 初始化 Git 仓库
- [ ] 首次提交（建议 message：`chore: open-source initial release`）
- [ ] 创建 GitHub 仓库并推送
- [ ] 补充仓库 Topics 与简要介绍
