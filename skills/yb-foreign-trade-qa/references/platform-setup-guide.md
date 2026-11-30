# 跨平台安装与连接说明

本说明供后续部署使用。第一阶段交付本地文件。Skill、Notion 授权和平台工具是独立配置，需在同一个实际问答环境验证。

## 安装前准备

1. 从本项目取出整个 `skills/yb-foreign-trade-qa/` 文件夹。保留 `SKILL.md` 与 `references/` 的相对路径。用于上传的 ZIP 应按平台要求生成，Claude 上传时以 `yb-foreign-trade-qa/` 为压缩包顶层目录。
2. 确认当前账号、工作区及客户端可安装 Agent Skills、允许显式调用，并能同时使用获批的 Notion 读取连接。某个能力缺失时，将该客户端记为暂不可部署。
3. 确认该平台如何提供已授权的私有定位。项目的配置示例描述定位字段，Skill 本身不会自动读取或注册该 YAML。上传的 Skill 包只包含规则和参考文件，真实定位与授权信息由目标环境私下提供。

## 按平台加载

### ChatGPT

- 在支持自定义 Skills 的工作区，于 Plugins 的 Skills 页选择 Add，再选择从本机上传。提交前按上传入口的要求准备 Skill 文件或包，保留所需参考文件。可用性取决于账号和工作区权限。[ChatGPT Skills 帮助](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- 使用同一环境中已获批的只读连接。如果走自定义 MCP 入口，按工作区授权由相应管理者或获授权成员配置，并检查实际暴露的工具。[ChatGPT 自定义 MCP 连接](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
- 安装后在对话中明确点名 `yb-foreign-trade-qa`。客户端提供 Skill 选择器时，也可直接选择。随后确认实际加载和授权状态。

### Codex

- 本地项目环境可将整个 Skill 文件夹放在项目 `.agents/skills/` 下。也可按客户端文档选用个人 Skill 目录。用 `$yb-foreign-trade-qa` 显式调用，或在支持的客户端从 Skill 列表选择。[Codex Skills 文档](https://developers.openai.com/codex/skills)
- 通过 Codex 当前客户端的 MCP 设置或 CLI 配置获得批准的只读连接，查看实际注册的工具。执行位置和授权按当前客户端核验。[Codex MCP 文档](https://developers.openai.com/codex/mcp)

### Claude 与 Claude Code

- 在支持自定义 Skills 的 Claude 客户端启用所需能力，于 Customize → Skills 上传仅包含 Skill 文件夹的 ZIP。使用时明确点名 `yb-foreign-trade-qa`，确认该 Skill 已启用并加载。[Claude Skills 帮助](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- Claude 中通过获批的连接入口配置支持的远程 MCP。确认本次会话启用了所需的只读连接。[Claude 连接器帮助](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)
- Claude Code 可将文件夹放在项目 `.claude/skills/` 下，使用 `/yb-foreign-trade-qa` 调用，连接通过 Claude Code 的 MCP 配置单独设置。[Claude Code Skills](https://code.claude.com/docs/en/skills) · [Claude Code MCP](https://code.claude.com/docs/en/mcp)

### Cursor

- 将完整文件夹放在项目 `.cursor/skills/` 或 `.agents/skills/` 下。在 Agent 的调用菜单中选用该 Skill，或明确点名，并核对其已被发现。[Cursor Skills 文档](https://cursor.com/docs/skills)
- 通过 Cursor 的 MCP 设置接入符合条件的只读连接，检查当前 Agent 暴露的实际工具及其权限。[Cursor MCP 文档](https://cursor.com/docs/mcp)

### 其他 Agent Skills 客户端

按客户端的 Skill 目录或上传入口加载文件夹，通过启用的 MCP 读取连接提供访问。用平台支持的方式显式点名，随后验证自动发现是否遵循 `description` 中的 YB 范围。各平台可使用不同的调用语法。[Agent Skills 规范](https://agentskills.io/specification)

## 验证双层只读

1. **Notion 权限层** 使用专用查看身份或具备读取能力的集成。检查共享范围、继承权限和身份在授权目标上的有效权限，仅授予 YB 相关规则页与所需库内容的查看能力。可通过权限设置和连接能力说明核验，禁止在正式库上发起写入来探测权限。
2. **Skill 指令层** 加载 [SKILL.md](../SKILL.md)，使业务问答仅用检索、读取、回查能力。若客户端支持工具限制，额外限制为实际需要的读取工具。
3. **官方 MCP 优先** 官方连接只有在验证源头只读后才用于 YB。使用官方连接无法实现时，采用源头和对外工具均已核验为只读的专用适配器。未验证时暂停，禁止用有编辑权的账号代替。
4. **按使用路径核验** 先确认同一会话能读取三份现行规则，再核查方法正文及状态、上下级关联、资料、档案与可访问的原件。可用性记录只保存必要的匿名信息。连接成功和内容读取分别验证。

若出现认证失败、页面不可访问、查询不完整或附件打不开，记录失败环节和受影响范围。按 [知识库结构与回查说明](yb-knowledge-base-guide.md) 对照路径，按主规则处理证据缺口。
