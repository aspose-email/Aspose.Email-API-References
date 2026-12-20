---
title: "枚举 MapiRecipientType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiRecipientType 枚举。定义 PR_RECIPIENT_TYPE 属性的消息收件人类型"
type: docs
weight: 17620
url: /zh/net/aspose.email.mapi/mapirecipienttype/
---
## MapiRecipientType enumeration

定义消息收件人的类型（`PR_RECIPIENT_TYPE` 属性）。

```csharp
public enum MapiRecipientType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| MAPI_BCC | `3` | 一个密件抄送 (BCC) 收件人。其他收件人看不到 BCC 收件人。 |
| MAPI_CC | `2` | 一个抄送 (CC) 收件人。 |
| MAPI_P1 | `268435456` | 收件人在之前的尝试中未收到消息；消息已重新发送。 |
| MAPI_SUBMITTED | `-2147483648` | 收件人已收到消息且不需要再次接收；消息已重新发送。可与 `MAPI_TO`、`MAPI_CC` 或 `MAPI_BCC` 组合使用。 |
| MAPI_TO | `1` | 主要（To）收件人。 |
| Unknown | `-1` | 类型未知。 |

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


