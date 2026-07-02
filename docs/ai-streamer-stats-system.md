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

## 核心流程

1. 运营或主播选择日期、平台和主播。
2. 上传直播后台截图。
3. 后端保存图片文件。
4. 后端调用 AI 图片识别接口。
5. AI 返回结构化 JSON 数据。
6. 系统展示识别结果，允许人工校对。
7. 校对后保存为正式统计记录。
8. 后台按日、周、月生成统计报表。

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

## 数据表草案

### streamers

- id
- name
- platform
- account_name
- team_name
- status
- created_at
- updated_at

### report_uploads

- id
- streamer_id
- report_date
- image_url
- ai_raw_result
- confidence
- status
- created_by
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
- created_at
- updated_at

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
