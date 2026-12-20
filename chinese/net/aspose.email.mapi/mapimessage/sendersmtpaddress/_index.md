---
title: "MapiMessage.SenderSmtpAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 属性。获取或设置发送者的 SMTP 地址。"
type: docs
weight: 270
url: /zh/net/aspose.email.mapi/mapimessage/sendersmtpaddress/
---
## MapiMessage.SenderSmtpAddress property

获取或设置发件人的 SMTP 地址。

```csharp
public string SenderSmtpAddress { get; set; }
```

### Property Value

发送者的 SMTP 地址。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 地址无效。 |

## 备注

当发送者地址为其他类型（例如 Exchange (`EX`) 地址）时使用此属性。设置地址还会更新发送者的搜索键和 EntryID；将其设置为 `null` 或空字符串会清除它们。

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


