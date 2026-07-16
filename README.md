# Agent Skills

Cursor / Claude Agent 专用技能库。每个子目录是一个独立 skill，可直接安装到本地。

## 安装

将需要的 skill 目录复制到 Cursor 个人技能路径：

```bash
cp -r ding-peng-perspective ~/.cursor/skills/
```

或在项目中使用：

```bash
cp -r ding-peng-perspective /path/to/your-project/.cursor/skills/
```

## 技能列表

| Skill | 说明 |
|-------|------|
| [ding-peng-perspective](./ding-peng-perspective/) | 丁鹏 A 股量化思维框架：因子、回测、容量、策略失效与多资产配置 |

## 目录结构

```
skill-name/
├── SKILL.md              # 主技能文件（含 YAML frontmatter）
└── references/           # 可选参考资料
```

## 许可

各 skill 内容基于公开资料整理，仅供学习与个人使用。
