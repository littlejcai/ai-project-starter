# 按需设计参考

根据当前用户任务、使用场景和品牌选择参考。选型前可以看案例、文档和预览。把采用的规则及来源记入 Demo 说明，第一次确认后归入项目自己的 `DESIGN.md`。有持续检索、截图或审查需求时，按项目选工具。

技术栈确认后，按目标平台决定是否引入组件源码、动效库或运行时依赖。产品里的装饰性动效在首版 MVP 验收交付后按需实现。

| 当前问题 | Agent 要提取或验证的内容 | 参考入口 |
| --- | --- | --- |
| 核心任务缺少同类产品参考 | 查找相近的页面和状态，记录操作入口、信息顺序和必要反馈。需要时通过 MCP 检索。 | [UXKIN](https://github.com/uxkin/agent) |
| 官网或展示页需要构图参考 | 选目标相近的案例，记录内容顺序、视觉层级和移动端布局。 | [Awwwards](https://www.awwwards.com/) · [Awwwards 社区 MCP](https://github.com/dmitrysyzonenko/awwwards-mcp) · [Godly](https://godly.design/) · [Godly 社区 MCP](https://github.com/noahchalifour/godly-mcp-server) |
| 需要视觉规则样例或设计方向 | 从案例提取排版、间距和颜色用途，或基于业务简报生成候选方向，在核心页面验证。 | [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) · [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| 需要探索配色 | 把候选色分配给背景、文字、主操作和状态，在实际页面检查对比度。 | [Color Hunt](https://colorhunt.co/) |
| 需要审查已可操作的 Demo | 对具体页面或核心路径使用 `critique` 或 `audit`，结合实际截图和交互复核发现。 | [Impeccable](https://github.com/pbakaus/impeccable) |
| 需要组织 `DESIGN.md` 的结构 | 参考设计规则和变量的组织方式，填入本项目已确认的内容。 | [Google Labs DESIGN.md 格式](https://github.com/google-labs-code/design.md) |
| 需要具体组件或交互样例 | 选型前可参考预览。选定 React 后才考虑接入源码，核对组件依赖、许可和端侧表现。需要接入工具时，查官方仓库的 shadcn MCP 指引。 | [React Bits](https://github.com/DavidHDev/react-bits) |
| 已选用 Motion 实现 Web 动效 | 查实现文档和示例，明确触发条件、时长和减少动态效果时的行为，在目标设备验证。 | [Motion AI Kit](https://motion.dev/docs/ai-kit-context) |
| 展示页或宣传视频需要动效样例 | 可提前参考运动方式、时长和缓动。确认目标环境支持 Canvas 2D 后，再考虑复用示例代码。 | [Motion Prompt](https://github.com/showheyohtaki/motion-prompt) |
