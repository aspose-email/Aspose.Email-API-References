---
title: "ExchangeClient.FetchAttachment"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。获取附件。"
type: docs
weight: 160
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/fetchattachment/
---
## ExchangeClient.FetchAttachment method

获取附件

```csharp
public Attachment FetchAttachment(string attachmentUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| attachmentUri | 字符串 | 附件 URI。(可以使用 ListMessages(folder, ExchangeListMessagesOptions.FetchAttachmentInformation) 方法检索附件 URI。) |

### 返回值

[`Attachment`](../../../aspose.email/attachment/) that represents fetched attachment

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *attachmentUri* 为 null 或 empty。 |

### 另请参见

* class [Attachment](../../../aspose.email/attachment/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


