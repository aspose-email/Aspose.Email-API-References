---
title: "枚举 DeliveryNotificationOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.DeliveryNotificationOptions 枚举。定义 SMTP 服务器何时向发件人发送投递状态通知。可以组合这些值。"
type: docs
weight: 16120
url: /zh/net/aspose.email/deliverynotificationoptions/
---
## DeliveryNotificationOptions enumeration

定义 SMTP 服务器何时向发件人发送投递状态通知。可以组合这些值。

```csharp
[Flags]
public enum DeliveryNotificationOptions
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 无偏好；服务器决定是否发送通知。 |
| OnSuccess | `1` | 在消息投递时通知。 |
| OnFailure | `2` | 在投递失败时通知。 |
| Delay | `4` | 在投递延迟时通知。 |
| Never | `8000000` | 永不发送通知。 |

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


