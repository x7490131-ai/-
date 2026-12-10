# Work Buddy 接入说明：WorldTrip AI

本目录说明如何把仓库中的通用旅行 Skill 接入 Work Buddy。它不是已注册的 Work Buddy MCP Skill，也不会单靠复制文件就自动获得酒店库存或预订权限。

## 文件来源

- 通用 Skill：`../SKILL.md`
- Codex Skill：`../.agents/skills/worldtrip-ai/SKILL.md`

## Work Buddy 原生 Skill 的必要组成

依据 Work Buddy 官方开发文档，原生 MCP Skill 由 Python Op 和知识库声明共同组成：

1. 在 Work Buddy 仓库中找到对应领域的 `work_buddy/mcp_server/ops/<domain>_ops.py`，实现 Python callable，并通过 `register_op("op.wb.<name>", fn)` 注册。
2. 在 `knowledge/store/<domain>/<name>.md` 建立声明，frontmatter 至少按当前 Work Buddy 版本要求提供 `kind: skill`、`skill_name`、`op`、`category`、`parameters`。
3. 重启 Work Buddy MCP 服务，使新增 Python Op 被加载。
4. 按当前版本要求完成会话初始化，然后通过 `wb_search` 搜索技能，确认注册和参数 schema，再使用 `wb_run` 执行。
5. 为新增 Op 编写单元测试；不要将模型自由判断逻辑硬编码为确定性 Op。复杂旅行规划更适合由 Agent 读取通用 Skill 后进行推理，Op 负责确定性的检索/格式化/存储动作。

## 建议的集成拆分

- `worldtrip_plan`：接收出发地、目的地、日期、同行人、预算和偏好，输出结构化行程草案。
- `worldtrip_hotel_search`：只有在接入真实酒店搜索供应商或浏览器工具后才实现；输入城市、入住/退房日期、人数、房间数和预算，输出真实酒店、房型、含税总价、取消政策、来源链接和查询时间。
- `worldtrip_hotel_compare`：对已经检索到的候选酒店进行统一口径比较，不生成虚假价格或库存。
- `worldtrip_trip_links`：生成经验证的交通、地图、餐厅、门票和酒店页面链接。
- `worldtrip_save_trip`：仅在用户明确授权并确认私有存储目标后保存行程/订单摘要。

## 酒店预订安全要求

- 没有酒店供应商/API/浏览器搜索能力时，只提供平台搜索入口，不声称有实时空房。
- 展示含税总价、房型、入住人数、取消政策、押金和额外费用；无法核实的字段标记待确认。
- 下单、付款、取消和改期前，必须展示完整订单摘要并取得用户明确确认。
- 不收集密码、验证码、支付密码或完整银行卡号。
- 订单号、证件信息和电子凭证只保存在用户授权的私有位置，绝不提交到公开 GitHub。
- 超时或工具返回不确定状态时，不得声称预订成功。

## 验收

- 在 Work Buddy 中用 `wb_search("worldtrip_plan")` 和 `wb_search("worldtrip_hotel_search")` 检查已注册技能。
- 对缺少日期/人数的酒店请求，确认会先追问必要信息。
- 对有工具和无工具两种环境分别测试：前者返回真实来源与查询时间，后者明确降级为搜索入口。
- 测试未经确认不能提交订单/付款/取消。
- 测试私人订单凭证不会写入公开仓库。

## 官方技术文档

- Development Mode：<https://docs.work-buddy.ai/handbook/dev_dev-mode/>
- MCP Gateway：<https://docs.work-buddy.ai/handbook/operations_mcp-gateway/>

注意：本仓库当前不包含用户本机 Work Buddy 的 Python 运行时代码，也未连接其 MCP 网关。因此这里完成的是 Skill 规则与接入规格；要完成原生注册，还需要在实际 Work Buddy 代码仓库中实现并部署对应 Op。
