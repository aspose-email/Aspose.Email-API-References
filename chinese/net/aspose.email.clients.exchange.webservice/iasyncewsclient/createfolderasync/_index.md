---
title: "IAsyncEwsClient.CreateFolderAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。创建新文件夹"
type: docs
weight: 100
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/createfolderasync/
---
## IAsyncEwsClient.CreateFolderAsync method

创建新文件夹。

```csharp
public Task<ExchangeFolderInfo> CreateFolderAsync(string parentFolderUri, string name, 
    ExchangeFolderPermissionCollection permissions = null, string folderClass = null, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | 字符串 | 父文件夹的 URI |
| 名称 | 字符串 | 新文件夹的名称 |
| permissions | ExchangeFolderPermissionCollection | 新文件夹的权限 |
| folderClass | 字符串 | 新文件夹的类 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

返回文件夹信息

### 另请参见

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeFolderPermissionCollection](../../../aspose.email.clients.exchange/exchangefolderpermissioncollection/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


