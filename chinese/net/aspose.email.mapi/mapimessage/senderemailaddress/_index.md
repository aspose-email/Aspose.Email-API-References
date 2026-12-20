---
title: "MapiMessage.SenderEmailAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 属性。获取或设置消息发送者的电子邮件地址"
type: docs
weight: 250
url: /zh/net/aspose.email.mapi/mapimessage/senderemailaddress/
---
## MapiMessage.SenderEmailAddress property

获取或设置消息发件人的电子邮件地址。

```csharp
public string SenderEmailAddress { get; set; }
```

### Property Value

发件人的电子邮件地址。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 地址无效。 |

## 备注

设置地址还会更新发件人的搜索键和 EntryID。将其设置为 `null` 或空字符串会清除这些值。

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


