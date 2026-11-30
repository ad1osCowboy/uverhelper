# UverHelper 最小诊断循环 v1

## 入口和调用链

浏览器把问题和当前聊天的 session_id 提交给 POST /ask。新对话清空浏览器保存的会话标识，服务端为首个成功回合分配新会话。开发者中心继续使用原有接口和独立归档。

改造前，uvhelper_web.py 的 process_support_message 依次处理任务队列、UVER 可用性、设备校验、日志分流和日志步骤。它按分支调用 log_download_workflow.py 或以子进程运行 uverhelper_chat.py。SupportWorkflow 用 SQLite 保存宏观工单状态。旧的全局锁会让两个客户的请求争用同一把锁。

当前客户入口调用 support_workflow.run_mdl。模型识别语言、任务和有原文依据的事实。代码校验字段后执行诊断树，模型在允许的双语内容中组织回复。关键操作、链接、图片标记和验证问题随节点提供。

```mermaid
flowchart TD
  U["客户消息和会话标识"] --> L["DeepSeek 语义提取"]
  L --> C["合并有来源的事实"]
  C --> S["读取任务和当前节点"]
  S --> T["执行诊断树"]
  T -->|需要资料| R["按节点检索"]
  T -->|步骤已确定| O["DeepSeek 组织回复"]
  R --> O
  O --> V["验证内容和顺序"]
  V --> D["SQLite 提交会话和 Trace"]
  D --> U
```

## 文件与职责

| 文件 | 职责 |
| --- | --- |
| uvhelper_web.py | 保留聊天界面、问答历史和开发者接口，客户请求进入统一循环 |
| support_workflow.py | 保留旧工单的读取和兼容入口，导出 run_mdl |
| mdl_workflow.py | 协调每轮工作、任务切换、错误处理和提交 |
| llm_engine.py | 调用 deepseek-v4-pro，校验抽取结果、回复块和措辞选项 |
| password_help.py | 按机型生成飞机 Wi-Fi、导出工具 CMD 或澄清问题的双语回复；在最终发送时读取对应配置值 |
| context_manager.py | 保存事实及原文证据，按会话版本提交 SQLite 事务 |
| state_manager.py | 保存任务状态、节点和等待验证的条件 |
| diagnostic_engine.py | 加载注册表，验证引用，执行 BDU 并检测循环 |
| rag_engine.py | 按节点标签筛选现有知识检索结果，校验引用 |
| diagnostic_trees/tree_registry.json | 将任务映射到版本化的树 |
| diagnostic_trees/log_download.json | 飞机、机库和平台日志下载的双语判断与操作 |
| tests/test_mdl.py | 可重复的模拟模型验收，包括会话隔离和 API 异常 |
| tests/live_acceptance.py | 使用临时数据库和合成提问调用真实模型，断言每轮节点 |

## 节点规范

树包含 tree_id、tree_version、supported_intents、entry_node、fields、nodes。fields 声明布尔值或允许的枚举值。每个节点包含 type 和中英文 text。以下示例省略了目标节点的定义。

```json
{
  "ENTRY": {
    "type": "BDU",
    "condition": "uver_available",
    "yes": "UVER_TARGET",
    "no": "LOCAL",
    "text": {"zh":"您可以使用 UVER 吗？","en":"Can you use UVER?"}
  }
}
```

布尔条件只有确认后才走 yes 或 no。枚举条件使用 in 比较。未知值停在当前节点。ACTION 的 next 必须指向验证用的 BDU。RESOLVED 和 ESCALATED 为终点。日志树在客户确认文件已保存后才结束对应日志任务。有线机库流程先确认连线，再验证 ping，最后按原日志目标操作工具。

新增诊断树时，在独立 JSON 文件声明字段和节点，向注册表添加任务映射，用测试副本加载后走通未知、成功和失败三条路径。执行器不解释 Python 或 Shell 表达式。新增专用术语、旧会话映射或复合任务行为，可能还需扩充语义说明或任务适配。

## 会话、状态与 Trace

| 数据 | 典型字段 |
| --- | --- |
| Context | 字段值、原文证据、确认时间、回合标识 |
| State | active_task、active_tree、tree_version、current_node、pending_question、status、mdl_cycle、diagnostic_history、completed_actions、failed_attempts |
| 单轮 Trace | 输入、结构化提取、字段变化、前后状态、节点判断、检索标记及来源、各阶段耗时、模型调用次数、输出校验、回复或错误类型 |

mdl_sessions 保存当前会话版本。mdl_turns 按会话和回合保存记录。一次成功回合在同一个事务中写入状态与 Trace。模型异常会写入失败回合，客户可以重试。普通客户对话不会写入开发者知识库。

例如，S220 客户在 TAIL 节点问 “What is a tail adapter? I don't have that.” 时，语义提取给出 tail_adapter_available=false 和术语请求。诊断进入 WIFI，先解释尾插，再问能否连接飞机 Wi-Fi。此前记录的 uver_available=false 仍有效。

## 验证范围

自动化场景涵盖中英文、S220、三种机库和两种日志目标、否定与修正、连接反馈、任务切换、会话隔离、超时与无效响应、外部 JSON 树加载以及 LOG-01 至 LOG-06 的软件回归。真实模型验收和设备验收分别记录。软件对话通过不能证明现场已经成功导出可用文件。

## 2026-11-30 发布验收

日志树共 59 个节点，含 34 个 BDU、23 个 ACTION 和两个终点。服务器隔离副本通过 8 个自动化测试方法，其中一个方法轮测三种机库、两种日志目标和两种语言。真实 DeepSeek V4 Pro 验收使用独立临时数据库，5 组共 13 轮全部返回 HTTP 风格状态 200，并命中断言节点。

| 实测场景 | 结果 |
| --- | --- |
| S220 六轮 | 确认 UVER → 客户否定后选择现场入口 → 直连飞机 → 否定尾插后解释并询问 Wi-Fi → 客户修正 UVER 条件后回到平台 → 确认文件保存后结束 |
| K03 三轮 | 对应机库接线 → 已接电脑后验证 ping → 失败后保留机型、连接方式和任务 |
| S400E 两轮 | Type-C 导出 → 追问端口时显示主从口说明和图片，仍在原操作节点 |
| 同时报出飞机和机库 | 保留两个型号和无 UVER 条件，只询问日志目标 |
| 已同步但下载无反应 | 提供现场导出或人工支持 |

生产后端和独立 Caddy 代理均已启动，生产 /ask 已用合成问题验证。公网浏览器通过 S220 英文多轮、新对话后中文提问及 S400E 图片追问。390 像素浏览器视口内可以提交并收到回复，页面内容宽度为 390 像素。仍需现场确认实际导出文件、内容和对应架次。本次未使用开发者账号执行完整纠错归档回归。进入不受诊断树覆盖的任务时，知识库引用仍须按问题逐项验证。

<a id="s220-password-fix"></a>

## 11 月 30 日补丁 · S220 密码追问

**复现**　S220 客户走到 Wi-Fi 导出步骤后询问飞机 Wi-Fi 或工具 CMD 密码，旧回复会重发工具链接、导出步骤和保存确认。迁移到 MDL 时遗漏了旧入口的两类密码追问。模型可以识别这是追问，但输出端没有对应内容，于是再次发送当前 ACTION 的完整文本。

**修复位置**　`llm_engine.py` 区分 `aircraft_wifi_password`、`export_tool_password`、`which_password`。`mdl_workflow.py` 保留当前操作和等待确认的条件；如果需要澄清，只在本会话记录 `password_choice_pending`。客户接着说“无线的”或“CMD”即可选定。已确认的适用机型由 `password_help.py` 选择对应回复；`uvhelper_web.py` 在写完问答历史后，将占位符替换成服务端配置值。

**回归方法**　使用同一个会话完成下列六轮。核对实际返回值时与测试环境配置比较，报告仅记录是否匹配。

| 回合 | 客户消息或动作 | 预期 |
| --- | --- | --- |
| 1 | S220 直连飞机 Wi-Fi 导出，无 UVER 和尾插 | 进入 `S200_WIFI` |
| 2 | “What's the Wi-Fi password for connecting to the drone?” | 回复飞机 Wi-Fi 默认值 |
| 3 | “What's the password for the log export tool in CMD?” | 回复工具默认值，提醒保留末尾英文句号 |
| 4 | 已提及两种密码，客户问该用哪一个 | 只追问指飞机 Wi-Fi 还是工具 CMD |
| 5 | “无线的” | 用中文回复飞机 Wi-Fi 默认值 |
| 6 | “日志文件已经保存到我的电脑了。” | 原任务进入 `resolved` |

隔离副本和生产 `/ask` 均通过这六轮真实模型对话；原有 8 个自动化测试方法通过。设备能否用默认值连接、工具能否导出对应架次，仍需现场验证。
