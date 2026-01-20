# AWS EventBridge Scheduler 迁移指南

从 EventBridge Rules + Lambda 迁移到 EventBridge Scheduler 的实践与反思。

## 在线阅读

👉 **https://joseph19820124.github.io/aws-scheduler-guide/**

## 背景

实现 EC2 定时开关机时，最初使用了 EventBridge Rules + Lambda 方案，后发现这是 AWS 标记为 **Legacy** 的方案。迁移到 EventBridge Scheduler 后，架构大幅简化。

## 核心问题

**为什么之前必须用 Lambda，现在可以跳过？**

| 方案 | 调用 AWS API |
|------|-------------|
| EventBridge Rules (Legacy) | ❌ 需要 Lambda 中转 |
| EventBridge Scheduler | ✅ 直接调用 (Universal Target) |

## 架构对比

```
之前: EventBridge Rule → Lambda → boto3 → EC2 API
现在: EventBridge Scheduler → EC2 API (直接)
```

## 关键发现

- EventBridge Scheduler 引入 **Universal Target**，支持 270+ 服务、6,000+ API
- 使用特殊 ARN 格式：`arn:aws:scheduler:::aws-sdk:ec2:startInstances`
- 原生支持时区（如 `Asia/Shanghai`），无需手动转 UTC
- 每月 1400 万次免费调用

## 参考链接

- [EventBridge Scheduler 官方文档](https://docs.aws.amazon.com/eventbridge/latest/userguide/using-eventbridge-scheduler.html)
- [Introducing Amazon EventBridge Scheduler](https://aws.amazon.com/blogs/compute/introducing-amazon-eventbridge-scheduler/)

## License

MIT
