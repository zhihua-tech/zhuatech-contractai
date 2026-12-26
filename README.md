# Zhuatech ContractAI｜知华合同智能审查平台

## 合同台账与执行历史

通过正式工作台下达、查询和反馈合同。进度取自真实数据；按部门隔离，提交支持回执重放与并发冲突检查。详情关联同部门同编号的核算异常。主管可暂停执行、调整数量与截止日、记录原因并恢复，历史回执保留提交时的进度。升级依次执行 Flyway 至 V4。[操作和回执说明](docs/EXECUTION.md)。

## 履约保函金额与到期衔接：异常处理与独立复核

在 [专项核算工作台](docs/REVIEW-DESK.md) 查看结果，选择异常条目登记、修正和提交复核。关联保函原件及验真记录，核对履约期与金额缺口。支持退回重提、逾期筛选和逐版查阅，提交人不能复核自己的记录。执行核算不写库，确认登记后保存选中记录及处置历史。升级需执行 Flyway V2。

## 本次升级：履约保函金额与到期衔接

检查有效保函金额是否达到合同要求，且保函到期不早于履约结束加缓冲天数，失效保函不计覆盖。不自动签约或释放保函。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

**单独执行核算**时：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 本次功能更新：合同履约期限台账计算

基于明确的到期日与提前提醒天数生成逾期、临期、正常、完成状态及逾期天数，按日期稳定排序；不自动通知或变更合同。 登录后从「业务计算工具」进入，支持真实后端校验与结果导出。详见[接口、示例与边界说明](docs/AI_BUSINESS_UPGRADE_20261023.md)。本次不改变既有许可及联系方式。

[简体中文](README.md) | [English](README.en.md)

面向中小企业法务、采购、销售和项目交付团队的合同全生命周期社区版。系统对必备条款、无限责任、付款偏离、重大金额、自动续约与到期日进行可解释评分，不替代法务人员作出最终决定。

[知华科技官网](https://www.zhuatech.cn/) · 上海如静知华信息科技有限公司 · Java 包名 `cn.zhuatech.contractai`

![合同风险审查中心](docs/images/contractai-admin.png)

## 一条合同如何被处理

`文件接入 → 条款解析 → 风险评估 → 业务会签 → 签署归档 → 履约/续约提醒`

- 条款比对：识别必备、替代与禁止条款，展示原文位置和风险解释。
- 风险路由：重大金额、无限责任和非标准付款自动进入相应审批队列。
- 履约跟踪：维护交付、付款、保密、终止和续约义务。
- 人工门禁：所有模型结果都是建议，签署决定由授权业务与法务人员完成。
- 审计留痕：保存版本差异、规则版本、审查意见与会签记录。

### 经办人移动工作台

![合同协同移动端](docs/images/contractai-h5.png)

## 技术与运行

后端采用 Java 21、Spring Boot、Spring Security/JWT、JPA、Flyway；前端采用 Vue 3、Vite、Pinia；生产数据库使用 MySQL 8，测试使用 H2。

```bash
docker compose up --build
```

打开 `http://localhost:5173`。演示账号：`admin / Demo@2026`、`operator / Demo@2026`。核心接口：`POST /api/ai/contract/analyze`。更多说明见 [API](docs/api.md)、[架构](docs/architecture.md)和[数据库](docs/database.md)。

## 使用边界与服务

本工程仅限个人非商业学习、研究和技术交流，**不得商用**。企业内部使用、生产部署、SaaS、实施交付、收费服务、品牌替换或商业再发行，须事先取得上海如静知华信息科技有限公司书面授权，详见 [LICENSE](LICENSE)。

需要合同管理、法务数字化、AI 私有化、软件外包、FDE 或深度开发定制，请访问[知华科技官网](https://www.zhuatech.cn/)或扫码咨询：

| 微信咨询一 | 微信咨询二 |
| --- | --- |
| ![微信咨询一](docs/images/zhuatech-wechat-consulting.png) | ![微信咨询二](docs/images/zhuatech-wechat-consulting-2.png) |

Copyright © 2026 上海如静知华信息科技有限公司

## 企业级合同 AI 审查发布

`POST /api/enterprise/contractai/contract-review-publication` 对审查结论执行条款追溯、法域、保密、隐私、重大风险升级与法务批准门禁。

## 合同义务履约与续约监控

`POST /api/enterprise/contractai/obligation-execution` 将付款、交付、报告、合规和续约义务转换为可执行台账，计算到期/逾期状态与暴露金额，并处理履约证据、例外审批、交易对手制裁、法务保全和自动续约通知期。详见[义务履约说明](docs/ENTERPRISE_OBLIGATION_EXECUTION.md)。

新增 `POST /api/enterprise/contractai/contract-review-publication`，覆盖引用、条款追溯、法域、保密、个人信息、风险升级、法务复核和审计，返回 `PUBLISH / COUNSEL_REVIEW / BLOCKED`。详见 [审查发布说明](docs/ENTERPRISE_REVIEW_PUBLICATION.md)。

## 合同组合风险监控

`POST /api/enterprise/contractai/portfolio-risk` 汇总交易对手敞口，检查单一交易对手集中度、高风险法域、制裁命中和自动续约通知窗口，输出 `MONITOR / REVIEW / BLOCKED`，补齐单份合同之外的组合风险视角。

## 输入对照与版本化快照

在既有「履约保函金额与到期衔接」基础上，新增 `/comparison.html`：基准与候选两组数据都由当前真实算法重算，按编号展示新增、移除、逐字段变化和精确数值差，支持筛选、分页和全量导出。原核算入口可导出输入快照，对照页经后端完整校验后整体导入；失败不覆盖当前输入。

快照区分项目、字段契约及算法版本。建议较宽松不代表风险已下降，输入摘要不是签名；操作人和时间仅为响应元数据，不是持久化审计。本次未新增模型调用或业务写入，也不代表全系统生产认证。详见[输入对照操作与接口说明](docs/INPUT-COMPARISON.md)。
