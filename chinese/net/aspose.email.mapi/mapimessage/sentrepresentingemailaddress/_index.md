---
title: "MapiMessage.SentRepresentingEmailAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 属性。获取或设置代表其发送消息的用户的电子邮件地址"
type: docs
weight: 290
url: /zh/net/aspose.email.mapi/mapimessage/sentrepresentingemailaddress/
---
## MapiMessage.SentRepresentingEmailAddress property

获取或设置代表其发送消息的用户的电子邮件地址。

```csharp
public string SentRepresentingEmailAddress { get; set; }
```

### Property Value

电子邮件地址。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 地址无效。 |

## 备注

设置地址还会更新该用户的搜索键和 EntryID。将地址设置为 `null` 或空字符串会清除它们。

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


