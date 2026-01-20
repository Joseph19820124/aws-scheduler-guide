# 从 EventBridge Rules + Lambda 迁移到 EventBridge Scheduler

> 一次 AWS 定时任务架构的反思与优化

## 背景

我需要实现 EC2 实例的定时开关机功能：每天早上 8:00 开机，晚上 18:00 关机（中国时间）。

最初的实现方案使用了 **EventBridge Rules + Lambda**，后来发现这是 AWS 标记为 **Legacy** 的方案。迁移到 **EventBridge Scheduler** 后，架构大幅简化。

本文记录这次迁移的核心问题：**为什么之前必须用 Lambda，现在可以跳过？**

---

## 架构对比

### 之前：EventBridge Rules + Lambda（Legacy）

```
┌─────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐
│  EventBridge Rule   │ ──── │   Lambda Function   │ ──── │     EC2 API         │
│  (cron trigger)     │      │   (Python/boto3)    │      │  StartInstances     │
└─────────────────────┘      └─────────────────────┘      └─────────────────────┘
```

**需要的资源：**
- 2 个 EventBridge Rules（开机、关机）
- 2 个 Lambda Functions
- 1 个 IAM Role（给 Lambda 用）
- Lambda 代码维护

### 现在：EventBridge Scheduler（推荐）

```
┌─────────────────────┐      ┌─────────────────────┐
│ EventBridge         │ ──── │     EC2 API         │
│ Scheduler           │      │  StartInstances     │
└─────────────────────┘      └─────────────────────┘
```

**需要的资源：**
- 2 个 Schedules（开机、关机）
- 1 个 IAM Role（给 Scheduler 用）
- **无需 Lambda，无需代码**

---

## 核心问题：为什么之前必须用 Lambda？

### EventBridge Rules 的限制

EventBridge Rules 的设计初衷是 **事件路由**，它的 Target（目标）是有限的预定义列表：

| 支持的 Target 类型 |
|-------------------|
| Lambda Function |
| SNS Topic |
| SQS Queue |
| Kinesis Stream |
| Step Functions |
| ECS Task |
| ... (约 20 种) |

**注意：这个列表不包含任意 AWS API 调用。**

如果你想调用 `ec2:StartInstances`，EventBridge Rules 无法直接做到。你必须：

1. 创建一个 Lambda Function
2. 在 Lambda 中用 SDK (boto3) 调用 EC2 API
3. 让 EventBridge Rule 触发这个 Lambda

```python
# 之前的 Lambda 代码
import boto3

def lambda_handler(event, context):
    ec2 = boto3.client('ec2')
    ec2.start_instances(InstanceIds=['i-0a65e38615afa91ca'])
    return {'statusCode': 200}
```

Lambda 在这里只是一个 **"胶水层"**，它的唯一作用就是把 EventBridge 的触发转换为 EC2 API 调用。

---

## EventBridge Scheduler 的突破：Universal Target

### 什么是 Universal Target？

EventBridge Scheduler 引入了 **Universal Target** 概念，允许直接调用 **任意 AWS API**。

官方数据：
- 支持 **270+ AWS 服务**
- 支持 **6,000+ API 操作**

这意味着你可以直接告诉 Scheduler：

> "每天早上 8 点，调用 `ec2:StartInstances`，参数是 `InstanceIds: [i-xxx]`"

不需要任何中间层。

### 技术实现

Scheduler 使用特殊的 ARN 格式来指定 AWS SDK 调用：

```
arn:aws:scheduler:::aws-sdk:<service>:<apiAction>
```

例如：
- `arn:aws:scheduler:::aws-sdk:ec2:startInstances` - 启动 EC2
- `arn:aws:scheduler:::aws-sdk:ec2:stopInstances` - 停止 EC2
- `arn:aws:scheduler:::aws-sdk:s3:putObject` - 写入 S3
- `arn:aws:scheduler:::aws-sdk:sns:publish` - 发送 SNS 消息

### 创建 Schedule 的命令

```bash
aws scheduler create-schedule \
  --name "StartEC2-8AM-Shanghai" \
  --schedule-expression "cron(0 8 * * ? *)" \
  --schedule-expression-timezone "Asia/Shanghai" \
  --flexible-time-window '{"Mode": "OFF"}' \
  --target '{
    "Arn": "arn:aws:scheduler:::aws-sdk:ec2:startInstances",
    "RoleArn": "arn:aws:iam::123456789012:role/EC2SchedulerRole",
    "Input": "{\"InstanceIds\": [\"i-0a65e38615afa91ca\"]}"
  }'
```

关键点：
- `Arn`: 使用 `aws-sdk:ec2:startInstances` 直接指定 API
- `Input`: 就是 API 的参数，JSON 格式
- `RoleArn`: Scheduler assume 这个角色来调用 API

---

## 对比总结

| 特性 | EventBridge Rules (Legacy) | EventBridge Scheduler |
|------|---------------------------|----------------------|
| 调用任意 AWS API | ❌ 需要 Lambda 中转 | ✅ 直接调用 |
| 支持的目标 | ~20 种预定义 | 6,000+ API |
| 时区支持 | ❌ 只能用 UTC | ✅ 原生支持 |
| 配额 | 300 规则/账户 | 100 万/账户 |
| 一次性调度 | ❌ 不支持 | ✅ 支持 |
| 需要代码 | ✅ Lambda 代码 | ❌ 纯配置 |
| 冷启动延迟 | ✅ Lambda 冷启动 | ❌ 无 |

---

## 为什么 AWS 做了这个改变？

### 1. 减少不必要的复杂性

很多用户创建 Lambda 只是为了调用另一个 AWS 服务。这种模式：
- 增加了维护成本（代码、依赖、运行时版本）
- 引入了额外的故障点
- 增加了延迟（Lambda 冷启动）
- 浪费了资源

### 2. Serverless 的进一步演进

Serverless 的理念是 **"不要管理你不需要管理的东西"**。

如果你的 Lambda 只是一个 API 调用的包装，那你其实不需要 Lambda。Scheduler 让你连这个包装都省了。

### 3. 更好的权限模型

使用 Lambda 时，权限是这样的：
```
EventBridge → (invoke) → Lambda → (IAM Role) → EC2 API
```

使用 Scheduler 时：
```
Scheduler → (IAM Role) → EC2 API
```

链路更短，权限更清晰，审计更简单。

---

## 迁移清单

### 删除旧资源

```bash
# 1. 移除 Rule 的 Target
aws events remove-targets --rule "StartEC2-Daily" --ids "Target1"

# 2. 删除 Rule
aws events delete-rule --name "StartEC2-Daily"

# 3. 删除 Lambda
aws lambda delete-function --function-name StartEC2Instance

# 4. 删除旧 IAM Role（先删 policy）
aws iam delete-role-policy --role-name OldRole --policy-name Policy
aws iam delete-role --role-name OldRole
```

### 创建新资源

```bash
# 1. 创建 IAM Role（trust scheduler.amazonaws.com）
aws iam create-role --role-name EC2SchedulerRole \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "scheduler.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# 2. 附加 EC2 权限
aws iam put-role-policy --role-name EC2SchedulerRole \
  --policy-name EC2StartStop \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"],
      "Resource": "arn:aws:ec2:REGION:ACCOUNT:instance/INSTANCE_ID"
    }]
  }'

# 3. 创建 Schedule
aws scheduler create-schedule --name "StartEC2-8AM" \
  --schedule-expression "cron(0 8 * * ? *)" \
  --schedule-expression-timezone "Asia/Shanghai" \
  --flexible-time-window '{"Mode": "OFF"}' \
  --target '{
    "Arn": "arn:aws:scheduler:::aws-sdk:ec2:startInstances",
    "RoleArn": "arn:aws:iam::ACCOUNT:role/EC2SchedulerRole",
    "Input": "{\"InstanceIds\": [\"INSTANCE_ID\"]}"
  }'
```

---

## 结论

| 之前 | 现在 |
|------|------|
| EventBridge Rules 只能触发有限的 Target | EventBridge Scheduler 可以调用任意 AWS API |
| 需要 Lambda 作为"胶水层" | 直接配置，无需代码 |
| 手动转换时区 | 原生时区支持 |
| 多个资源协作 | 单一资源搞定 |

**核心变化**：AWS 通过 Universal Target 让 Scheduler 能够直接调用任意 AWS API，消除了对 Lambda "胶水层" 的需求。

这是 Serverless 理念的进一步演进：**能用配置解决的，就不要写代码。**

---

## 参考链接

- [EventBridge Scheduler 官方文档](https://docs.aws.amazon.com/eventbridge/latest/userguide/using-eventbridge-scheduler.html)
- [Creating a scheduled rule (legacy)](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html)
- [Introducing Amazon EventBridge Scheduler](https://aws.amazon.com/blogs/compute/introducing-amazon-eventbridge-scheduler/)

---

*最后更新：2026-01-20*
