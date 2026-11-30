# YB Foreign Trade Knowledge Assistant

`yb-foreign-trade-qa` 是面向「YB 外贸方法知识库」的只读问答 Skill。它检索 Notion 中的已确认方法，核对适用条件和原文出处，并在依据不足时说明缺口。用户提供具体业务情境时，它可以把原书方法应用到该情境，并明确标注本次应用建议。

v0.9.0-rc 是公开候选版。新版第 9 节的四项定向复测（06、11、02b、02c）已通过。当前版本的 33 项全量复测和跨平台验收仍待完成。v1.0 在两项验收达标后发布。

LICENSE 目前为占位，许可待定，在许可确定前不授予使用、复制、修改或再分发权利。

Skill 由 `SKILL.md` 和两份参考文件组成。Notion 读取由目标平台的已授权只读连接提供。各平台的运行能力和验收结果以实际记录为准。

## 项目结构

```text
yb-foreign-trade-knowledge-skill/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── skills/
│   └── yb-foreign-trade-qa/
│       ├── SKILL.md
│       └── references/
│           ├── yb-knowledge-base-guide.md
│           └── platform-setup-guide.md
├── tests/
│   ├── test-cases.md
│   └── evaluation-rules.md
└── config/
    └── notion-config.example.yaml
```

## 安装与使用

1. 解压项目，找到 `skills/yb-foreign-trade-qa/`。本地目录安装应保留整个 Skill 文件夹和其中的 `references/`。上传型平台需按其要求单独打包 Skill 文件夹。
2. 确认目标平台能加载 Agent Skills，并能在同一工作环境调用已获授权的 Notion MCP 读取能力。ChatGPT 和 Claude 的上传入口、Codex 和 Cursor 的本地发现目录、各自的连接方式均以对应客户端为准。[跨平台安装与连接说明](skills/yb-foreign-trade-qa/references/platform-setup-guide.md)
3. 在 Notion 侧使用专用查看身份或已核验的只读集成，仅开放必要页面。优先验证官方 MCP，无法实现源头只读时使用经过验证的专用只读适配器。Skill 指令同时禁止所有 Notion 写入。
4. 如需私有定位，复制 [配置示例](config/notion-config.example.yaml) 为 `config/notion-config.local.yaml`，将真实定位符保留在私有环境。授权在平台授权设置或安全凭据存储中完成。模板用于记录定位，需按客户端支持的方式提供这些定位信息。
5. 加载后可明确点名，例如「请使用 yb-foreign-trade-qa，查 YB 知识库里如何处理客户要求账期的问题」。支持自动触发的平台也可以依据描述，在用户明确指定 YB 或工作环境已配置为使用 YB 时加载本 Skill。

安装文件不会授予 Notion 访问权限。每个使用者须获得数据拥有方授权。正常问答需能读取《智能体使用规则》《资料写入规则》《YB 整理配置》，以及定位已确认方法所需的页面。无法读取的环节应如实报告。

## 查看规则与验收

- 核心规则和执行顺序见 [SKILL.md](skills/yb-foreign-trade-qa/SKILL.md)。
- 库结构、定位与证据回查见 [知识库结构与回查说明](skills/yb-foreign-trade-qa/references/yb-knowledge-base-guide.md)。
- 用同一套 [测试场景](tests/test-cases.md) 和 [验收规则](tests/evaluation-rules.md) 分平台验证。连接故障测试单列，平台安装成功只证明安装入口可用。
- 当前 [LICENSE](LICENSE) 为占位文件，许可待定。文件变更见 [CHANGELOG.md](CHANGELOG.md)。
