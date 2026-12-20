---
title: "JmapClient.Send"
second_title: "Aspose.Email 的 .NET API 参考"
description: "JmapClient 方法。导入并提交带有明确选择的身份和草稿文件夹的 MailMessage"
type: docs
weight: 320
url: /zh/net/aspose.email.clients.jmap/jmapclient/send/
---
## JmapClient.Send method

导入并提交带有明确选择的身份和草稿文件夹的 MailMessage。

```csharp
public string Send(MailMessage message, string identityId, string draftsFolderId, 
    CancellationToken cancellationToken = default)
```

## 备注

提交失败时，已导入的草稿会被保留；JmapException.ObjectId 包含其 ID。成功表示提交已被接受，而不是交付已完成。

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [JmapClient](../)
* namespace [Aspose.Email.Clients.Jmap](../../jmapclient/)
* assembly [Aspose.Email](../../../)


