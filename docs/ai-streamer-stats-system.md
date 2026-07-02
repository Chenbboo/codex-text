# AI 主播直播数据统计后台

## 项目定位

这是一个用于统计主播直播数据的后台系统。

主播或运营上传直播后台截图，系统通过 AI 图片识别提取关键数据，再把数据保存到数据库中，用于日报、周报、月报、排行榜和趋势分析。

一句话目标：

```text
AI 负责从截图里识别数据，系统负责校对、汇总、排行和导出。
```

## 技术选型

本项目不从 0 开始开发，选择基于开源后台框架改造。

推荐底座：

```text
RuoYi-Vue3
```

选择原因：

- 前端使用 Vue3、Vite、Element Plus、Pinia
- 后端使用 Spring Boot、Spring Security、JWT、MyBatis
- 已内置登录、用户管理、角色管理、菜单权限和后台布局
- 适合在现有后台基础上新增主播统计业务模块
- 学习资料多，适合训练 GitHub 工作流和二次开发

改造原则：

- 保留 RuoYi-Vue3 原有登录、权限、菜单、用户和角色体系
- 新增“主播统计”业务菜单
- 不直接改动框架核心代码，优先新增业务模块
- 先完成 MVP，再逐步接入真实 AI 识别和报表导出

## 使用角色

### 管理员

- 管理主播账号
- 查看所有统计数据
- 审核 AI 识别结果
- 导出 Excel 报表
- 查看团队排名和异常数据

### 运营

- 上传主播截图
- 校对识别结果
- 查看自己负责主播的数据
- 生成日报和周报

### 主播

- 上传直播数据截图
- 查看自己的历史数据
- 查看基础排名和趋势

## 权限矩阵

| 功能 | 管理员 | 运营 | 主播 |
| --- | --- | --- | --- |
| 查看全局数据看板 | 可以 | 可以查看负责团队 | 不可以 |
| 查看个人数据看板 | 可以 | 可以查看负责主播 | 可以查看自己 |
| 主播管理 | 可以新增、编辑、停用 | 可以查看负责主播 | 不可以 |
| 运营账号管理 | 可以 | 不可以 | 不可以 |
| 上传截图 | 可以 | 可以 | 可以 |
| AI 识别结果校对 | 可以 | 可以校对负责主播 | 只可校对自己上传的记录 |
| 审核为正式数据 | 可以 | 可以审核负责主播 | 不可以 |
| 删除上传记录 | 可以 | 可以删除未审核记录 | 可以删除自己未审核记录 |
| 查看排行榜 | 可以查看全部 | 可以查看负责团队 | 可以查看公开排名 |
| 导出 Excel | 可以导出全部 | 可以导出负责范围 | 不可以 |
| 系统配置 | 可以 | 不可以 | 不可以 |

数据权限规则：

- 管理员可以查看和管理所有数据。
- 运营只能查看自己负责的主播、团队或平台数据。
- 主播只能查看自己的上传记录、识别结果和个人统计。
- 已审核的数据不能由主播直接修改。
- 已进入月报的数据只能由管理员回退或修正。

## 核心流程

1. 运营或主播选择日期、平台和主播。
2. 上传直播后台截图。
3. 后端保存图片文件。
4. 后端调用 AI 图片识别接口。
5. AI 返回结构化 JSON 数据。
6. 系统展示识别结果，允许人工校对。
7. 校对后保存为正式统计记录。
8. 后台按日、周、月生成统计报表。

## 业务状态

### 上传记录状态

- 待识别：图片已上传，AI 尚未处理。
- 识别中：AI 正在识别图片内容。
- 待校对：AI 已返回结果，等待人工确认。
- 待审核：运营或主播已校对，等待管理员或运营审核。
- 已入库：审核通过，生成正式统计记录。
- 识别失败：AI 未能提取有效数据。
- 已作废：重复上传或数据无效。

### 统计记录状态

- 草稿：来自 AI 识别结果，尚未确认。
- 已确认：人工校对完成。
- 已审核：进入正式统计。
- 已回退：审核后发现问题，退回重新校对。

## AI 图片识别目标字段

基础字段：

- 主播姓名
- 主播账号
- 平台
- 统计日期
- 直播场次
- 直播时长

流量字段：

- 观看人数
- 场观人数
- 最高在线人数
- 新增粉丝数
- 点赞数
- 评论数
- 分享数

交易字段：

- GMV
- 订单数
- 成交人数
- 客单价
- 退款金额
- 退款订单数
- 转化率

收益字段：

- 礼物收入
- 打赏人数
- 佣金收入

质量字段：

- AI 识别置信度
- 截图是否完整
- 是否需要人工复核
- 异常说明

## AI 返回 JSON 示例

```json
{
  "streamerName": "张三",
  "platform": "抖音",
  "reportDate": "2026-07-01",
  "liveSessions": 2,
  "liveDurationMinutes": 360,
  "viewers": 12800,
  "peakOnlineUsers": 860,
  "newFollowers": 320,
  "likes": 45000,
  "comments": 2300,
  "shares": 180,
  "gmv": 56800.5,
  "orders": 430,
  "buyers": 390,
  "averageOrderValue": 132.09,
  "refundAmount": 1200,
  "refundOrders": 8,
  "conversionRate": 0.0336,
  "giftIncome": 3600,
  "confidence": 0.86,
  "needsReview": true,
  "notes": "截图中 GMV 和退款金额清晰，转化率需要人工确认。"
}
```

## 统计报表

### 日报

- 今日总 GMV
- 今日总订单数
- 今日总直播时长
- 今日新增粉丝
- 今日主播排名
- 今日异常数据

### 周报

- 每位主播周 GMV
- 每位主播周直播时长
- 每位主播周新增粉丝
- GMV 环比变化
- 订单数环比变化
- 高增长主播
- 低表现主播

### 月报

- 月度 GMV 排行榜
- 月度收入排行榜
- 月度直播时长排行榜
- 平台数据占比
- 团队汇总数据

## 排行榜

- GMV 排名
- 订单数排名
- 新增粉丝排名
- 礼物收入排名
- 直播时长排名
- 转化率排名
- 退款率排名

## 异常提醒

系统需要标记这些异常情况：

- GMV 突然下降
- 订单数明显异常
- 退款率过高
- 直播时长不足
- 截图识别失败
- 图片缺少关键区域
- AI 识别置信度过低

异常处理规则：

- AI 识别置信度低于 0.75，必须进入人工复核。
- 同一主播、同一日期、同一平台重复上传时，提示用户选择覆盖或作废旧记录。
- 缺少 GMV、订单数、直播时长等关键字段时，不能直接入库。
- 退款率高于配置阈值时，进入异常提醒列表。
- 直播时长低于团队要求时，进入异常提醒列表。
- 人工修改 AI 识别结果时，需要记录修改人、修改时间和修改前后的值。

## 数据表草案

### streamers

- id
- name
- platform
- account_name
- team_name
- operator_user_id
- status
- created_at
- updated_at

### report_uploads

- id
- streamer_id
- report_date
- image_url
- ai_raw_result
- corrected_result
- confidence
- status
- created_by
- reviewed_by
- reviewed_at
- fail_reason
- created_at
- updated_at

### streamer_daily_stats

- id
- streamer_id
- platform
- report_date
- live_sessions
- live_duration_minutes
- viewers
- peak_online_users
- new_followers
- likes
- comments
- shares
- gmv
- orders
- buyers
- average_order_value
- refund_amount
- refund_orders
- conversion_rate
- gift_income
- source_upload_id
- reviewed_by
- reviewed_at
- status
- remark
- created_at
- updated_at

### ai_recognition_logs

- id
- upload_id
- request_id
- model
- prompt_version
- input_image_url
- raw_response
- parsed_result
- success
- error_message
- duration_ms
- created_at

### correction_logs

- id
- upload_id
- field_name
- old_value
- new_value
- corrected_by
- corrected_at

## 页面清单

### 1. 登录页

沿用 RuoYi-Vue3 登录页。

需要支持：

- 用户名密码登录
- 验证码
- 登录后根据角色展示不同菜单

### 2. 首页数据看板

面向管理员和运营。

核心指标：

- 今日 GMV
- 今日订单数
- 今日直播时长
- 今日新增粉丝
- 今日上传截图数
- 今日待复核数
- 今日异常数

图表：

- 近 7 日 GMV 趋势
- 近 7 日订单数趋势
- 平台 GMV 占比
- 主播 GMV TOP 10

筛选条件：

- 日期范围
- 平台
- 团队
- 运营

### 3. 主播管理页

功能：

- 新增主播
- 编辑主播
- 停用主播
- 分配负责运营
- 按平台、团队、状态筛选

表格字段：

- 主播姓名
- 平台
- 主播账号
- 所属团队
- 负责运营
- 状态
- 创建时间
- 操作

### 4. 截图上传页

功能：

- 选择主播
- 选择平台
- 选择统计日期
- 上传一张或多张截图
- 提交 AI 识别

上传限制：

- 支持 jpg、jpeg、png、webp
- 单张图片建议不超过 10MB
- 同一主播同一天允许多张截图，但需要归并到同一统计记录

### 5. AI 识别校对页

功能：

- 查看原始截图
- 查看 AI 识别字段
- 人工修改识别结果
- 标记字段是否可信
- 保存草稿
- 提交审核

页面布局：

- 左侧显示上传截图
- 右侧显示识别字段表单
- 底部显示 AI 备注、置信度和异常提示

校对字段：

- 主播
- 平台
- 日期
- 直播场次
- 直播时长
- GMV
- 订单数
- 新增粉丝
- 礼物收入
- 退款金额
- 退款订单数
- 转化率

### 6. 审核入库页

面向管理员和运营。

功能：

- 查看待审核记录
- 对比 AI 原始结果和人工校对结果
- 审核通过
- 退回校对
- 作废记录

### 7. 日统计报表页

功能：

- 按日期查看主播统计
- 按平台、团队、运营、主播筛选
- 查看合计数据
- 导出 Excel

表格字段：

- 日期
- 主播
- 平台
- 团队
- 直播时长
- GMV
- 订单数
- 新增粉丝
- 礼物收入
- 退款金额
- 退款率
- 转化率
- 数据状态

### 8. 主播排行榜页

排行榜类型：

- GMV 排行榜
- 订单数排行榜
- 新增粉丝排行榜
- 直播时长排行榜
- 礼物收入排行榜
- 转化率排行榜
- 退款率排行榜

筛选条件：

- 日期范围
- 平台
- 团队
- 运营

### 9. 异常提醒页

功能：

- 查看异常记录
- 按异常类型筛选
- 标记已处理
- 填写处理备注

异常类型：

- 识别失败
- 低置信度
- 缺少关键字段
- GMV 异常下降
- 退款率过高
- 直播时长不足
- 重复上传

### 10. 个人数据页

面向主播。

功能：

- 查看自己每日数据
- 查看个人趋势
- 查看自己的上传记录
- 上传截图
- 查看自己的排名

## 第一阶段 MVP

第一阶段只做最小可用版本：

1. 主播管理
2. 图片上传
3. AI 识别截图数据
4. 人工校对识别结果
5. 保存每日统计
6. 查看日统计列表
7. GMV 排行榜
8. 导出 Excel

## 接口草案

### 主播管理

- `GET /streamer/list`：分页查询主播
- `GET /streamer/{id}`：查看主播详情
- `POST /streamer`：新增主播
- `PUT /streamer`：编辑主播
- `DELETE /streamer/{id}`：删除或停用主播

### 上传与识别

- `POST /streamer-report/upload`：上传截图
- `POST /streamer-report/{uploadId}/recognize`：发起 AI 识别
- `GET /streamer-report/{uploadId}`：查看上传记录和识别结果
- `PUT /streamer-report/{uploadId}/correct`：保存人工校对结果
- `POST /streamer-report/{uploadId}/submit`：提交审核
- `POST /streamer-report/{uploadId}/approve`：审核入库
- `POST /streamer-report/{uploadId}/reject`：退回校对
- `POST /streamer-report/{uploadId}/void`：作废记录

### 统计报表

- `GET /streamer-stats/daily`：查询日统计
- `GET /streamer-stats/summary`：查询汇总指标
- `GET /streamer-stats/ranking`：查询排行榜
- `GET /streamer-stats/trend`：查询趋势图
- `GET /streamer-stats/export`：导出 Excel

## AI 识别要求

AI 图片识别必须返回结构化 JSON，不允许只返回自然语言描述。

识别结果需要包含：

- 字段值
- 字段置信度
- 整体置信度
- 缺失字段列表
- 异常说明
- 是否建议人工复核

字段级结构示例：

```json
{
  "field": "gmv",
  "label": "GMV",
  "value": 56800.5,
  "confidence": 0.92,
  "sourceText": "成交金额 56,800.50",
  "needsReview": false
}
```

整体返回示例：

```json
{
  "success": true,
  "overallConfidence": 0.86,
  "missingFields": ["conversionRate"],
  "needsReview": true,
  "fields": [
    {
      "field": "gmv",
      "label": "GMV",
      "value": 56800.5,
      "confidence": 0.92,
      "sourceText": "成交金额 56,800.50",
      "needsReview": false
    }
  ],
  "notes": "转化率区域较模糊，建议人工确认。"
}
```

## AI 失败处理

### 识别失败

触发条件：

- 图片打不开
- 图片过于模糊
- 图片不是直播后台截图
- AI 未返回合法 JSON
- 关键字段全部缺失

处理方式：

- 上传记录状态改为“识别失败”
- 保存失败原因
- 允许重新识别
- 允许重新上传截图

### 低置信度

触发条件：

- 整体置信度低于 0.75
- GMV、订单数、直播时长任一关键字段置信度低于 0.75

处理方式：

- 上传记录进入“待校对”
- 页面突出显示低置信度字段
- 禁止直接审核入库

### 重复上传

判断条件：

- 同一主播
- 同一平台
- 同一统计日期
- 已存在待审核或已入库记录

处理方式：

- 提醒用户发现重复数据
- 允许保留旧记录
- 允许作废旧记录并使用新记录
- 允许将多张截图合并为同一天统计

## MVP 验收标准

第一阶段完成后，需要满足：

1. 管理员可以登录后台。
2. 管理员可以新增、编辑、停用主播。
3. 运营或主播可以上传直播截图。
4. 系统可以调用 AI，返回结构化识别结果。
5. 用户可以在页面上修改 AI 识别字段。
6. 审核通过后，数据进入日统计表。
7. 日统计页面可以按日期、主播、平台筛选。
8. GMV 排行榜可以正常展示。
9. Excel 导出可以导出当前筛选结果。
10. 识别失败、低置信度、重复上传有明确提示。

## 非 MVP 范围

第一阶段暂不做：

- 多租户
- 移动端 App
- 自动生成完整经营分析报告
- 复杂审批流
- 多平台自动拉取接口
- 财务结算
- 主播绩效工资计算
- 企业微信/钉钉通知

这些可以放到第二阶段或第三阶段。

## 后续 GitHub Issue 拆分建议

1. 初始化 RuoYi-Vue3 前后端项目。
2. 新增主播管理模块。
3. 新增截图上传模块。
4. 新增 AI 识别接口。
5. 新增 AI 识别校对页面。
6. 新增审核入库流程。
7. 新增日统计报表页面。
8. 新增主播 GMV 排行榜。
9. 新增 Excel 导出。
10. 新增异常提醒页面。

## 基于 RuoYi-Vue3 的改造路线

### 阶段 1：跑通底座

- 克隆 RuoYi-Vue3 前端项目
- 克隆配套 RuoYi-Vue 后端项目
- 配置 MySQL 和 Redis
- 本地启动后端和前端
- 确认登录、菜单、角色、用户管理正常

### 阶段 2：新增业务菜单

- 新增一级菜单：主播统计
- 新增页面：主播管理
- 新增页面：截图上传
- 新增页面：AI 识别校对
- 新增页面：日统计报表
- 新增页面：主播排行榜

### 阶段 3：新增数据库表

- 新增 streamers 表
- 新增 report_uploads 表
- 新增 streamer_daily_stats 表
- 使用 RuoYi 代码生成器生成基础 CRUD

### 阶段 4：接入 AI 图片识别

- 后端新增图片上传接口
- 后端保存图片文件
- 后端调用 OpenAI 图片识别接口
- AI 返回结构化 JSON
- 前端展示识别结果并允许人工校对

### 阶段 5：统计与导出

- 实现日统计列表
- 实现 GMV 排行榜
- 实现主播维度筛选
- 实现日期范围筛选
- 实现 Excel 导出

## 训练目标

这个项目适合用来训练：

- GitHub issue、branch、commit、PR、review、merge
- Vue 后台页面开发
- Spring Boot API 开发
- MySQL 表设计
- 文件上传
- OpenAI 图片识别
- JSON 结构化输出
- 统计查询和排行榜
- Excel 导出
