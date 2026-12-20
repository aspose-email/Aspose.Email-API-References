---
title: "IAsyncEwsClient.MailDisablePublicFolderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。禁用公共文件夹的邮件"
type: docs
weight: 520
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/maildisablepublicfolderasync/
---
## IAsyncEwsClient.MailDisablePublicFolderAsync method

禁用公共文件夹的邮件功能。

```csharp
public Task MailDisablePublicFolderAsync(string folderUri, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 文件夹 URI |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* 为 `null` 或 `empty` |

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


