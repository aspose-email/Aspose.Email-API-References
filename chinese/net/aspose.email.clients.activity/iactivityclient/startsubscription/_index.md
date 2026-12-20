---
title: "IActivityClient.StartSubscription"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IActivityClient 方法。启动对指定内容类型的订阅。如果已存在对该内容类型的订阅，此操作用于更新活动 webhook 的属性、启用因通知失败过多而被禁用的 webhook、通过指定更晚的或空的过期日期重新启用已过期的 webhook、以及移除 webhook。"
type: docs
weight: 110
url: /zh/net/aspose.email.clients.activity/iactivityclient/startsubscription/
---
## IActivityClient.StartSubscription method

启动对指定内容类型的订阅。如果已存在对该内容类型的订阅，则此操作用于：- 更新活动 webhook 的属性 - 启用因失败通知过多而被禁用的 webhook - 通过指定更晚的或 null 的过期日期重新启用已过期的 webhook - 移除 webhook

```csharp
public Subscription StartSubscription(string contentType, Webhook webhook)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contentType | 字符串 | 指示内容类型。 |
| webhook | Webhook | 指示已配置的 webhook。 |

### 返回值

订阅的当前状态。

### 另请参见

* class [Subscription](../../subscription/)
* class [Webhook](../../webhook/)
* interface [IActivityClient](../)
* namespace [Aspose.Email.Clients.Activity](../../iactivityclient/)
* assembly [Aspose.Email](../../../)


