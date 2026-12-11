# 技术架构与集成基线

## 1. 架构原则

- 低复杂度、真实端到端、易维护。
- 家长无需技术配置；模型、API Key、Agent、OCR、语音、数据库和服务全部由平台托管。
- 首版只做响应式 Web 和数学教学闭环。
- 服务端管理密钥、权限、成本、额度与数据。
- 不使用假模型调用、Mock 业务成功或静态报告冒充真实能力。
- 不读取用户旧桌面、历史下载或其他项目文件；教育资料只来自用户明确批准的输入或合法、可追溯公开来源。

## 2. 建议技术栈（实施时可在验证后微调）

- 前端：Next.js + React + TypeScript。
- 后端：Python + FastAPI。
- 数据库：PostgreSQL；需要语义检索时再启用 pgvector。
- 数学验算：Python + SymPy。
- OCR：优先评估开源 PaddleOCR；只有必要时再引入付费服务。
- 语音：优先使用 DeepSeek ASR/TTS；若实测不能满足，再评估 Faster-Whisper/Kokoro 等备选。
- 图表：Recharts。
- 部署：Docker；开发阶段本地运行优先。
- 代码托管：独立 GitHub 仓库 AckNove/AI-tiancai。

不得擅自采购其他商业大模型 API 或产生额外付费服务支出；新增付费依赖需先经产品负责人批准。

## 3. 核心服务模块

1. Auth & Family：家长账户、家庭、授权关系。
2. Student Profile：孩子档案、年级、教材、学习目标。
3. Tutor Orchestrator：统一 AI 老师入口、教学流程与学科能力路由。
4. Math Teaching Engine：讲解、苏格拉底式提问、练习、纠错和复习。
5. Knowledge Assessment：知识点状态、证据和掌握度更新。
6. Learning Plan Engine：长期、阶段、每日计划及动态调整。
7. Memory Service：按孩子隔离的结构化长期记忆和按需检索。
8. Voice Service：ASR、TTS、语音文件处理和失败回退。
9. Image/OCR Service：题目图片上传、OCR 和结构化内容确认。
10. Parent Reporting：周报、阶段报告和高级版成长报告。
11. Billing & Credit Ledger：订阅、充值、额度、预扣、结算和对账。
12. Admin & Observability：配置、审计、成本、异常、日志和告警。

首版可采用模块化单体，避免过早微服务化；模块之间通过清晰服务边界和数据库事务约束。

## 4. DeepSeek 集成基线

- 文本教学通过服务端调用 DeepSeek API。
- API Key 只放服务端环境变量/密钥管理，不得进入前端包、日志或客户端响应。
- ASR：已核实独立接口 POST https://api.deepseek.com/v1/tools/asr。
- TTS：已核实独立接口 POST https://api.deepseek.com/v1/tools/tts。
- ASR 为整段上传后返回识别结果，非流式；TTS 支持 HTTP 流式输出及 WebSocket 分段能力。
- 已核实 TTS 音色 stella、tide；语音能力的最新接口参数、限制和价格在开发时必须重新查阅官方文档。
- 语音闭环：客户端录音 → 服务端 ASR → 教学模型 → 服务端 TTS → 客户端播放。
- 提供文本输入/输出回退。
- 需实测延迟、识别准确率、公式口述、粤语/普通话、音频大小限制、WebSocket 稳定性和实际成本。
- 不宣称实时双向语音；连续通话、打断/插话属于后续迭代。

## 5. 数据实体建议

- users / parent_accounts
- families / family_members
- students
- subscriptions / subscription_events
- credit_accounts / credit_transactions / credit_reservations
- payment_orders / payment_events
- student_profiles
- knowledge_nodes / student_knowledge_states / mastery_evidence
- learning_plans / learning_plan_tasks / plan_adjustments
- learning_sessions / messages
- exercises / attempts / error_patterns
- memory_records
- voice_assets / upload_assets
- parent_reports
- potential_observations / potential_evidence / potential_reports
- consent_records / data_deletion_requests
- audit_logs / model_usage_records

所有学生相关表必须有明确的家庭和孩子归属；数据库层和服务层双重实施访问隔离。不要仅依赖前端隐藏。

## 6. 教学和掌握度逻辑

- AI 优先引导学生思考，不直接代写作业。
- 多次错误时检查前置知识并更换解释方式。
- 一次答对不代表掌握。
- 掌握度由多次独立练习、迁移题、间隔复习和错误类型等证据综合更新。
- 数学结果和关键推导尽可能由 SymPy/确定性代码验算。
- 计划引擎根据掌握证据更新任务顺序和难度。
- 记录模型输出与工具验算结果，便于问题复盘。

## 7. 额度账本和支付架构

- 采用不可随意覆盖的流水账本。
- 请求前预扣额度；调用完成后按真实成本结算；失败释放或退款。
- 幂等键覆盖请求、支付回调、订阅发放和升级操作。
- 并发请求不得造成负余额或超扣。
- 成本记录至少细分文本模型、ASR、TTS、OCR、存储等通道。
- 真实支付可先接测试环境；没有完成真实通道联调时，明确标记未接入，不得模拟支付成功。
- 自动续费需独立授权记录和可取消状态。

## 8. 隐私与安全

- 家长/监护人授权后创建和管理孩子账户。
- 不满 14 周岁儿童个人信息按敏感个人信息要求处理。
- 语音原始录音默认不长期保存；如业务确需保存，必须说明目的、期限、权限并取得适当授权。
- 传输和存储加密；最小权限；审计访问。
- 支持查看、更正、导出和删除相关个人数据的流程。
- 不将学生数据用于未告知的训练、广告画像或跨用户共享。
- 对上传图片、语音和文本进行内容安全与滥用处理。

## 9. 部署与运维

- 本地开发优先，Docker 化。
- 提供 .env.example，不包含真实密钥。
- 提供数据库迁移、初始化数据（仅测试数据）、健康检查和启动脚本。
- 日志不得记录 API Key、原始敏感语音或不必要的儿童个人信息。
- 提供成本仪表、请求追踪、异常告警和备份恢复说明。


## 10. 核心数据资产：孩子学习档案

孩子学习档案是本项目的核心资产，技术实现必须优先保障其数据质量、连续性、可追溯性和安全性。不要把聊天消息表当作完整学习档案。

建议将档案拆为可审计的结构化域：
- student_profile：基础背景、目标、教材与偏好；
- knowledge_state + mastery_evidence：知识点状态及证据；
- error_patterns + exercise_attempts：错误模式、练习过程和纠正记录；
- teaching_preferences：有效讲解方式、节奏与互动偏好；
- learning_plan + plan_adjustments：长期/阶段/每日计划及调整原因；
- learning_events / growth_snapshots：学习活动与阶段成长快照；
- potential_observations / potential_evidence：高级版长期观察及证据。

关键设计要求：
1. 事件数据与当前档案状态分离；重要状态变更可追溯到原始证据。
2. 对模型生成的推断记录置信程度、依据和时间；不得伪装成客观事实。
3. 档案更新需有校验规则，避免模型幻觉覆盖已有可靠记录；家长更正优先级明确。
4. 教学编排和学习计划必须实际读取相关档案，不能只在报告页面展示。
5. 提供档案查看、更正、导出、删除及备份生命周期设计。
6. 所有查询、向量检索、缓存、异步任务均实施 family_id/student_id 权限隔离。
7. 原始聊天可按必要期限保存，但不应无限制地把所有历史消息当作模型上下文。
8. 不得将儿童档案用于未告知的模型训练、广告画像或跨用户共享。

## 11. 免费体验约束

产品已确认不提供免费体验。技术上不得默认创建免费试用订阅、免费试用额度或试用期自动转付费机制。家长访谈和非个性化产品演示不等于免费试用。
